## Instructions 

If you are using Laravel Valet you will need this to use a Custom Driver to work on OpenCFP locally. 

Here are the docs
[https://laravel.com/docs/valet](https://laravel.com/docs/valet)

1. Create a file called OpenCFPValetDriver.php
2. Save it to ~/.valet/Drivers
4. > valet secure SITE_NAME
5. > vim ~/.valet/Nginx/SiteName.conf
6. Modify location ~ \.php$ block to add the CFP_ENV parameter
7. > valet restart

Running valet secure is easy way to get the nginx conf file to show up in your valet folder, otherwise it is somewhere else you have to go digging for. As a bonus you can now work with SSL locally. 

## Code for Custom Driver

```
<?php

class OpenCFPValetDriver extends ValetDriver
{
    /**
     * Determine if the driver serves the request.
     *
     * @param  string  $sitePath
     * @param  string  $siteName
     * @param  string  $uri
     * @return bool
     */
    public function serves($sitePath, $siteName, $uri)
    {
        if (file_exists($sitePath . '/composer.json'))
        {
            $composer = json_decode(file_get_contents($sitePath . '/composer.json'), true);

            if($composer['name'] == 'opencfp/opencfp')
            {
                   return true;
            }
        }

        return false;

    }

    /**
     * Determine if the incoming request is for a static file.
     *
     * @param  string  $sitePath
     * @param  string  $siteName
     * @param  string  $uri
     * @return string|false
     */
    public function isStaticFile($sitePath, $siteName, $uri)
    {
        if (file_exists($staticFilePath = $sitePath.'/web/'.$uri)) {
            return $staticFilePath;
        }

        return false;
    }

    /**
     * Get the fully resolved path to the application's front controller.
     *
     * @param  string  $sitePath
     * @param  string  $siteName
     * @param  string  $uri
     * @return string
     */
    public function frontControllerPath($sitePath, $siteName, $uri)
    {
        return $sitePath.'/web/index.php';
    }
}
```