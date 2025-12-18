### HTTPS WordPress Docker Environment

Runs a local HTTPS WordPress site, with MySQL and phpMyAdmin, via Docker.

### Prerequisites
- **Operating system**: macOS
- **Docker Desktop**: Installed and running.
- **Docker Compose**: Bundled with recent Docker Desktop versions.

### Environment configuration
1. **Create your `.env` file**  
   Copy the provided example and adjust values as needed:
   ```sh
   cp env.example .env
   ```

2. **Key `.env` settings**
   - **`SITE_URL`**: The local domain you want to use (e.g. `wordpress.local`).  
   - **`PORT`**: HTTP port that Nginx listens on before redirecting to HTTPS (defaults to `80`).  
   - **`MYSQL_ROOT_PASSWORD`**: Root password for MySQL.  
   - **`MYSQL_DATABASE` / `MYSQL_USER` / `MYSQL_PASSWORD`**: Credentials used by WordPress.  
   - **`WP_CONTENT`**: Directory on your host mapped to WordPress `wp-content/plugins` (defaults to `./plugins`).  
   - **`WORDPRESS_TABLE_PREFIX`**: Table prefix for the WordPress database (e.g. `wp_`).  

### What the Docker stack contains
- **`proxy` (Nginx)**:  
  - Listens on `PORT` for HTTP and on `443` for HTTPS.  
  - Redirects HTTP to HTTPS.  
  - Terminates TLS using the self-signed certificates in `proxy/certs`.  
  - Proxies:
    - `/` → WordPress container (`wp` service).
    - `/pma/` → phpMyAdmin container (`pma` service).

- **`wp` (WordPress)**:  
  - Official `wordpress:latest` image.  
  - Serves WordPress over HTTP internally; traffic is secured by the Nginx proxy.  
  - Uses the database defined in the `.env` file.  
  - Mounts your local `WP_CONTENT` path into the container’s `wp-content/plugins` directory.

- **`pma` (phpMyAdmin)**:  
  - Official `phpmyadmin:latest` image.  
  - Accessible at `https://<SITE_URL>/pma/`.

- **`db` (MySQL)**:  
  - Official `mysql:latest` image.  
  - Credentials come from the `.env` file.

### What the scripts do

- **`./setup`** – **Full initial setup (one-time, or when regenerating everything)**  
  This script:
  - Loads variables from `.env`.  
  - Renders `proxy/conf/nginx.conf` from `proxy/conf/nginx.template.conf` using `SITE_URL` and `PORT`.  
  - Renders `openssl.conf` from `openssl.template.conf` using `SITE_URL`.  
  - Generates a new self‑signed SSL certificate and key into `proxy/certs/<SITE_URL>.pem` and `proxy/certs/<SITE_URL>.key`.  
  - Ensures `/etc/hosts` has an entry mapping `127.0.0.1` to `SITE_URL` (using `sudo`).  
  - Adds the generated certificate to the macOS System keychain as a trusted root (using `sudo security add-trusted-cert`).  
  - Runs `docker-compose down` then `docker-compose up -d` to (re)create and start the stack.  
  - Uses `curl` to check that `https://<SITE_URL>` is reachable and returns HTTP `200` or `302`.  
  - Opens your default browser to `https://<SITE_URL>/`.

  **Use this when**:
  - Running the project for the first time.  
  - You’ve changed `SITE_URL` or need to regenerate certificates.  

- **`./start`** – **Start or bring up the stack without regenerating certs**  
  This script:
  - Loads variables from `.env`.  
  - Tries `docker-compose start` to start existing containers.  
  - If they don’t exist yet, runs `docker-compose up -d`.  
  - Waits briefly for Nginx to become ready.  
  - Opens your browser at `https://<SITE_URL>/`.

  **Use this for** day‑to‑day starting of the environment once `./setup` has already been run.

- **`./exec`** – **Shell into the running web container via the proxy port**  
  This script:
  - Loads variables from `.env`.  
  - Looks up the container that is publishing `PORT` (the Nginx proxy).  
  - Executes an interactive bash shell inside that container:
    ```sh
    ./exec
    ```

- **`./db`** – **Open a MySQL shell inside the database container**  
  This script:
  - Loads variables from `.env`.  
  - Runs `mysql` inside the `wordpress-https-db-1` container, using `MYSQL_USER` and `MYSQL_DATABASE` from `.env`:
    ```sh
    ./db
    ```
  - You can then run SQL commands directly, e.g.:
    ```sql
    UPDATE wp_options
    SET option_value = '0'
    WHERE option_name = 'onesignal_plugin_migrated';
    ```

### Typical workflow for a new user
1. **Clone this repository**  
   ```sh
   git clone <this-repo-url>
   cd wordpress-https
   ```

2. **Create `.env` from the example and adjust if needed**  
   ```sh
   cp env.example .env
   # edit .env to set SITE_URL, passwords, etc.
   ```

3. **Run the one-time setup**  
   ```sh
   ./setup
   ```
   This will:
   - Generate and trust a self‑signed certificate for `SITE_URL`.  
   - Update `/etc/hosts`.  
   - Start WordPress, phpMyAdmin, and MySQL.  
   - Open `https://<SITE_URL>/` in your browser.

4. **Subsequent runs**  
   After the initial setup is complete, you can simply run:
   ```sh
   ./start
   ```
   to bring the environment back up and open the site.

5. **Access phpMyAdmin**  
   - Navigate to:  
     - `https://<SITE_URL>/pma/`

6. **Complete the WordPress installation**  
   - On first run, visit `https://<SITE_URL>/` in your browser and follow the standard WordPress setup wizard to configure:
     - Site title
     - Admin username
     - Admin password
     - Admin email
   - Once this is done, WordPress will be fully installed and ready for plugins.

7. **Activate the OneSignal plugin**  
   - The OneSignal plugin code is already present in the `plugins` directory and is mounted into the container.  
   - To activate it:
     - Go to `https://<SITE_URL>/wp-admin/` → **Plugins** and activate **“OneSignal – Web Push Notifications”**; or  
     - Use WP-CLI from the `wp` container (after WordPress is installed), for example:
       ```sh
       docker-compose exec wp bash
       wp plugin activate onesignal-free-web-push-notifications --path=/var/www/html --allow-root
       ```
   - For plugin details and configuration options, see the official plugin page:  
     [`https://en-gb.wordpress.org/plugins/onesignal-free-web-push-notifications/`](https://en-gb.wordpress.org/plugins/onesignal-free-web-push-notifications/)

### Notes and tips
- **Self‑signed certificate**:  
  The certificate is generated locally and added to the macOS System keychain as a trusted root so that your browser treats `https://<SITE_URL>` as secure.

- **Upload size and PHP limits**:  
  To increase upload limits, from a shell inside the web container you can adjust `.htaccess`. For example:
  ```apache
  php_value upload_max_filesize 256M
  php_value post_max_size 256M
  php_value max_execution_time 300
  php_value max_input_time 300
  ```

### Troubleshooting
- **Containers fail to start**:  
  - Ensure Docker Desktop is running.  
  - Run `docker-compose ps` to inspect container status.  

- **Browser shows certificate warning**:  
  - Confirm `./setup` completed without errors.  
  - Check that the certificate was added to the macOS System keychain and trusted.  

- **Domain does not resolve**:  
  - Check `/etc/hosts` for an entry that includes `127.0.0.1` and your `SITE_URL`.  
  - If missing, run `./setup` again to reapply the hosts entry.

### Resetting to a “new” state
If you want to completely reset this project as if it were freshly cloned (for example to re-run the whole flow from scratch), you can use:

```sh
./reset
```

This will:
- **Stop and remove Docker containers, networks, and volumes** for this project (`docker-compose down -v --remove-orphans`).  
- **Delete generated files**:
  - `proxy/conf/nginx.conf`
  - `openssl.conf`
  - all certificates in `proxy/certs/`  
- **Clean up host and certificate trust (if `SITE_URL` is defined in `.env`)**:
  - Remove the managed `127.0.0.1 <SITE_URL> # wordpress-https` entry from `/etc/hosts` (leaving other hostnames intact).  
  - Attempt to remove the corresponding self‑signed certificate from the macOS System keychain.  

After running `./reset`, you can:
- Recreate your `.env`:
  ```sh
  cp env.example .env
  ```
- Then run `./setup` again to regenerate certificates, containers, and the HTTPS WordPress environment.
