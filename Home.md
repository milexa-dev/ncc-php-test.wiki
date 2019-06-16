## Software Requirements
* MongoDB extension version => 1.5.2
* PHP 7.x
* Redis server v=4.0.9
## Installation
* Create a new DB
* Clone the project from github :
**`git clone https://github.com/milexa-dev/ncc-php-test.git`**
* Run composer to install the dependencies
**`composer install --no-interaction --ansi`**
* Install Laravel Mongodb
**`composer require jenssegers/mongodb`** 
* Uncomment service provider for **Laravel Mongodb** from **`config/app.php`** **line 179** 
* Once you’ve installed everything, copy **.env.example** to **.env**<br>
**`php -r "file_exists('.env') || copy('.env.example', '.env');"`**<br>
* Generate Security key using this command  **`php artisan key:generate --ansi`**
* Replace the following from the **.env** file<br>
**`DB_CONNECTION=mongodb`**<br>
**`APP_URL={your_hostname}`**<br>
**`DB_HOST={your_mongodb_server}`**<br>
**`DB_PORT={your_mongodb_port}`**<br>
**`DB_DATABASE={your_mongodb_db_name}`**<br>
**`DB_USERNAME={your_mongodb_username}`**<br>
**`DB_PASSWORD={your_mongodb_password}`**<br>
**`CACHE_DRIVER=redis`**<br><br>
* Run the migration from the project root using this command line :
**`php artisan migrate`**
* Extract CVE's file **`storage/app/csv/cve.csv.zip`** into **`storage/app/csv/cve.csv`**
* Import the CVE's file into mongodb database using Laravel command line
**`php artisan import:cve`**
## List of available endpoints

| Method | Interface | Example | Description |
| ------ | --------- | ----------- | ----------- |
| GET | /cve/:cveNumber  | http://**{your_hostname}**/api/cve/CVE-2019-0001 | Return a single CVE resource |
| GET | /cve             | http://**{your_hostname}**/api/cve  | Return multiple CVE resources using default values for offset, limit and year |
| GET | /cve/?offset=100             | http://**{your_hostname}**/api/cve/?offset=100  | Return multiple CVE resources using offset parameter 100 |
| GET | /cve/?limit=5             | http://**{your_hostname}**/api/cve/?limit=5  | Limit the number of results |
| GET | /cve/?year=2000             | http://**{your_hostname}**/api/cve/?year=2000  | Return multiple CVE resources filtred by year of the vulnerabilities publishing |

## List of available Unit Test
* **`phpunit --filter=cve_number_should_be_in_the_right_format`**
* **`phpunit --filter=offset_should_not_be_string`**
* **`phpunit --filter=limit_should_not_be_string_or_too_long`**
* **`phpunit --filter=year_should_not_be_string_or_too_long`**
