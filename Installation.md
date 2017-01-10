### Install in Xenforo

1. Download the [latest release](https://github.com/McAtze/-ITM-ctShariffSocialButtons/releases/latest)
2. Unzip the files and upload the files in the upload folder.
  * Since v1.24.0 it is no longer necessary to upload the files for updating the add-on. The `/js/itm/ctSSB/backend/` folder ist just needed for the service counters.
  * If you're had a new installation, you should upload all files.
3. Install the .xml in the AdminCP of your Xenforo.
4. If you want to use the counter in the buttons you should enable it in options and enter your domain in `/js/itm/ctSSB/backend/index.php`. For more information visit (https://github.com/heiseonline/shariff-backend-php)

### Example Config (Index.php)

You should change the domain part with your domain.  
If you like to show the facebook counter you had to setup the app_id.

Twitter doesn't support the counters anymore.

    `<?php
    require_once __DIR__.'/vendor/autoload.php';
    use Heise\Shariff\Backend;

    class Application
    {
        private static $configuration = [
            'cache' => [
                'ttl' => 60
            ],
            'domains' => [
                'www.heise.de',
                'www.ct.de'
            ],
            'services' => [
                'GooglePlus',
                'Facebook',
                'LinkedIn',
                'Reddit',
                'StumbleUpon',
                'Flattr',
                'Pinterest',
                'Xing',
                'AddThis'
            ],
            'Facebook' => [
                'app_id' => '1234567890',
                'secret' => 'terces'
            ]
        ];
        public static function run()
        {
            header('Content-type: application/json');
            $url = isset($_GET['url']) ? $_GET['url'] : '';
            if ($url) {
                $shariff = new Backend(self::$configuration);
                echo json_encode($shariff->get($url));
            } else {
                echo json_encode(null);
            }
        }
    }
    Application::run();`