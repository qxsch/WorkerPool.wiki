1. Install the required libs
    
    ```bash
    yum install php-process php-pcntl
    ```
    
1. Finally install the WorkerPool using composer:
    
    ```bash
    ./composer.phar require "qxsch/worker-pool" '*'
    ```
    
1. Optionally install proctitle **JUST IN CASE YOUR PHP VERSION IS _BELOW 5.5_**
    
    ```bash
    # in case your PHP Version is below 5.5, you can optionally install proctitle
    # !!! never install this with php versions equal or above 5.5!!!
    yum install php-pear php-devel
    pecl install proctitle
    echo 'extension=proctitle.so' > /etc/php.d/proctitle.ini
    ```
    
