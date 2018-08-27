
1. **开发PHP HTTP协议服务端**

  我们使用标签为 `php7mysql8` 的 `tangramor/docker-tars` 镜像来进行PHP HTTP协议服务端的开发（假设你用的是Windows）： 
  
  ```
  docker run --name mysql8 -e MYSQL_ROOT_PASSWORD=password -d -p 3306:3306 -v /c/Users/tangramor/mysql8_data:/var/lib/mysql mysql:8 --sql_mode="" --innodb_use_native_aio=0
  
  docker run -d -it --name tars_mysql8 --link mysql8 --env DBIP=mysql8 --env DBPort=3306 --env DBUser=root --env DBPassword=password -p 8080:8080 -p 80:80 -v /c/Users/tangramor/tars_mysql8_data:/data tangramor/docker-tars:php7mysql8
  ```
  
  这两个命令分别启动了mysql容器（8.0版）和  `tangramor/docker-tars:php7mysql8` 容器 **tars_mysql8**，并将本地的一个目录 `/c/Users/tangramor/Workspace/tars_mysql8_data` 挂载为容器的 /data 目录，同时它还把 8080 和 80 端口暴露出来了。
  
  我们进入 `/c/Users/tangramor/Workspace/tars_mysql8_data/web` 目录，在其下创建对应的目录结构： `scripts`、`src` 和 `tars`，
  
  ![DevPHPTest1](https://raw.githubusercontent.com/tangramor/docker-tars/master/docs/images/DevPHPTest1.png)
  

  在 `tars` 目录下创建 `tars.proto.php` 文件，对服务进行描述，我们在部署时会使用这些信息：

  ```
  <?php
  return array(
      'appName' => 'PHPTest',
      'serverName' => 'PHPHttpServer',
      'objName' => 'obj',
  );
  ```


  在 `src` 目录下创建 `component` 和 `controller` 两个目录，在 `src/component` 目录下新建文件 `Controller.php`:

  ```
  <?php
  /**
   * Created by PhpStorm.
   * User: liangchen
   * Date: 2018/5/8
   * Time: 下午2:43.
   */
  namespace HttpServer\component;
  use Tars\core\Request;
  use Tars\core\Response;
  class Controller
  {
      protected $request;
      protected $response;
      public function __construct(Request $request, Response $response)
      {
          // 验证cookie、get参数、post参数、文件上传
          $this->request = $request;
          $this->response = $response;
      }
      public function getResponse()
      {
          return $this->response;
      }
      public function getRequest()
      {
          return $this->request;
      }
      public function cookie($key, $value = '', $expire = 0, $path = '/', $domain = '', $secure = false, $httponly = false)
      {
          $this->response->cookie($key, $value, $expire, $path, $domain, $secure, $httponly);
      }
      // 给客户端发送数据
      public function sendRaw($result)
      {
          $this->response->send($result);
      }
      public function header($key, $value)
      {
          $this->response->header($key, $value);
      }
      public function status($http_status_code)
      {
          $this->response->status($http_status_code);
      }
  }
  ```


  在 `src/controller` 目录下新建文件 `IndexController.php` （注意：此文件在官方例子上做了删减）:

  ```
  <?php
  /**
   * Created by PhpStorm.
   * User: liangchen
   * Date: 2018/5/8
   * Time: 下午2:42.
   */
  namespace HttpServer\controller;
  use HttpServer\component\Controller;
  
  class IndexController extends Controller
  {
      // curl "172.16.0.161:28887/Index/index" -i
      public function actionIndex()
      {
          $this->cookie('key', 1, 10000000, '/', 'www.github.com');
          $this->sendRaw('success');
      }
      // curl "172.16.0.161:28887/Index/testHeader" -i
      public function actionTestHeader()
      {
          $this->header('test', 1111);
      }
      // curl "172.16.0.161:28887/Index/testStatus" -i
      public function actionTestStatus()
      {
          $this->status(401);
      }
      // Get请求
      // curl "172.16.0.161:28887/Index/get?param=1111&c=d&d=e&e=f" -i
      public function actionGet()
      {
          $param = $this->request->data['get']['param'];
          $this->sendRaw('success:'.$param);
      }
      // Post请求
      // curl -d "user=admin&passwd=12345678"  "172.16.0.161:28887/Index/post1" -i
      public function actionPost1()
      {
          // 对于content-type为application/x-www-form-urlencoded 的form data
          $admin = $this->request->data['post']['user'];
          $this->sendRaw('success:'.$admin);
      }
      // Post请求
      //curl -H "Content-Type:application/json" -X POST -d '{"user": "admin", "passwd":"12345678"}' "172.16.0.161:28887/Index/post2" -i
      public function actionPost2()
      {
          // 对于对于content-type为application/json
          $json = $this->request->data['post'];
          $admin = json_decode($json, true)['user'];
          $this->sendRaw('success:'.$admin);
      }
      // Get请求
      // curl -F "image=@profile.jpeg" -F "phone=123456789"  "172.16.0.161:28887/Index/file" -i
      public function actionFile()
      {
          $fileName = $this->request->data['files']['image']['name'];
          $type = $this->request->data['files']['image']['type'];
          $tmp_name = $this->request->data['files']['image']['tmp_name'];
          $size = $this->request->data['files']['image']['size'];
          $this->sendRaw('success:'.var_export($this->request->data['files']['image'], true));
      }
  }
  ```


  在 `src` 目录下新建 `index.php` 文件作为入口：

  ```
  <?php
  /**
   * Created by PhpStorm.
   * User: dingpanpan
   * Date: 2017/12/2
   * Time: 17:00.
   */
  require_once __DIR__.'/vendor/autoload.php';
  use \Tars\cmd\Command;
  //php tarsCmd.php  conf restart
  $config_path = $argv[1];
  $pos = strpos($config_path, '--config=');
  $config_path = substr($config_path, $pos + 9);
  $cmd = strtolower($argv[2]);
  $class = new Command($cmd, $config_path);
  $class->run();
  ```


  在 `src` 目录下新建 `composer.json`：

  ```
  {
      "name" : "tars-http-server-demo",
      "description": "tars http server",
      "require": {
          "phptars/tars-server": "~0.1",
          "phptars/tars-deploy": "~0.1",
          "phptars/tars2php": "~0.1",
          "phptars/tars-log": "~0.1",
          "ext-zip" : ">=0.0.1"
      },
      "autoload": {
          "psr-4": {
              "HttpServer\\" : "./"
          }
      },
      "minimum-stability": "stable",
      "scripts" : {
          "deploy" : "\\Tars\\deploy\\Deploy::run"
      },
      "repositories": {
          "tars": {
              "type": "composer",
              "url": "https://raw.githubusercontent.com/Tencent/Tars/master/php/dist/tarsphp.json"
          }
      }
  }
  ```


  在 `src` 下新建 `services.php`，注意 `namespaceName` 必须与上面的 `composer.json` 中配置的一致：

  ```
  <?php  
  // 以namespace的方式,在psr4的框架下对代码进行加载  
  return array(  
   'namespaceName' => 'HttpServer\\', 
   'monitorStoreConf' => [
     //'className' => Tars\monitor\cache\RedisStoreCache::class,
     //'config' => [
      // 'host' => '127.0.0.1',  
      // 'port' => 6379,  
      // 'password' => ':'
     //],
     'className' => Tars\monitor\cache\SwooleTableStoreCache::class,
     'config' => [
       'size' => 40960
     ]
   ]
  );  
  ```


  `monitorStoreConf` 为主调上报信息的存储配置

  * `className` 为主调上报信息的存储实现类的类名，默认为 `\Tars\monitor\cache\SwooleTableStoreCache::class` 使用swoole_table存储，tars-monitor中还提供了redis的存储方式，用户也可以自定义新的实现，但是必须实现 `\Tars\monitor\contract\StoreCacheInterface` 接口

  * `config` 为主调上报信息的存储实现类的配置信息，在实现类初始化时作为参数传入，默认对应swoole_table的size


  在 `src` 下新建 `conf` 目录，在 `src/conf` 目录下建立 `ENVConf.php`，注意修改tarsregistry的服务所在IP：

  ```
  <?php
  /**
   * Created by PhpStorm.
   * User: liangchen
   * Date: 2018/5/17
   * Time: 下午4:15.
   */
  namespace HttpServer\conf;
  class ENVConf
  {
      public static $locator
          = 'tars.tarsregistry.QueryObj@tcp -h 172.16.0.161 -p 17890';
      public static $socketMode = 2;
      public static function getTarsConf()
      {
          $table = $_SERVER->table;
          $result = $table->get('tars:php:tarsConf');
          $tarsConf = unserialize($result['tarsConfig']);
          return $tarsConf;
      }
  }
  ```

  运行 `docker exec -it tars_mysql8 bash` 进入容器 **tars_mysql8**，`cd /data/web/src` 进入工作目录。
  
  执行 `composer install` 加载依赖包；然后执行 `composer run-script deploy` 对项目进行打包，会在 `src` 目录下生成一个 .tgz 文件。


  打开Tars平台网页，点击“运维管理” => “模板管理”，拷贝 `tars.tarsphp.default` 的内容，在它的 `<server>` 标签下添加 `protocolName=http`，使用这个内容新建一个模板 `tarsphphttp`：

  ```
  <tars>
    <application>
      ...
      <client>
        ...
      </client>
      <server>
        ...
        protocolName=http
      </server>
    </application>
  </tars>
  ```

  将打好的包发布到Tars平台，记得选择php方式，协议选择**非Tars**协议，模版使用刚刚新建的 `tarsphphttp`。
  
  发布成功后，在系统里执行 `ps -ef` 会发现相关的进程。
  
  ![DeployPHPTest3](https://raw.githubusercontent.com/tangramor/docker-tars/master/docs/images/DeployPHPTest3.png)


  我们可以使用 `IndexController.php` 注释里的 curl 请求方式来测试相应的服务。

