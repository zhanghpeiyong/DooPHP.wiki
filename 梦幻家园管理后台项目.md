## 1.目录结构
<ol>
<li>app 主要存放我们自己编写的代码逻辑
	<ul>
		<li>global存放一些公共文件，例如全局css,js,多媒体资源文件</li>
		<li>protected 我们编写的核心逻辑文件</li>
			<ul>
				<li>class 公共基类</li>
				<li>config 公共配置文件(路由配置文件也在这里面)</li>
				<li>controller 控制器逻辑代码（MVC中的C）</li>
				<li>model 数据库业务逻辑层（MVC中的M）</li>
				<li>viewc 视图层（MVC中的C）,通过renderc渲染的，参数由renderc函数传递进页面</li>
			</ul>
		<li>tools 工具类</li>
		<li>vendor composer下载安装的相关库文件</li>
	</ul>
</li>
<li>cache 缓存文件存放的目录</li>
<li>cron 任务脚本文件夹
	<ul>
		<li>worker.sh脚本为启动脚本</li>
		<li>worker.ini默认任务</li>
	</ul>
</li>
<li>cron_script定时脚本，多与文件处理相关</li>
<li>dooframework 框架核心文件，一般不需要我们修改</li>
<li>log 项目日志文件</li>
<li>sql 存储数据库导出的数据文件</li>
</ol>
<img src="https://github.com/zhanghpeiyong/DooPHP/blob/master/folder.png">

## 2.项目执行流程

<img src="https://github.com/zhanghpeiyong/DooPHP/blob/master/111.png">

## 3.常见函数使用
	
_框架系统函数在dooframework文件夹中_

<ul>
<li>Common::export（'code','msg'） 返回json格式数据结果，code为错误码，msg为返回的消息内容</li>
<li>Common::doLog('日志信息','INFO、WARNING、ERROR日志等级'，'日志文件地址');</li>
<li>Common::getHeaderInfo('要获取的头信息参数名')获取指定header头信息<pre>Common::getHeaderInfo（'code','Authorization')</pre></li>
<li>Common::filterTag()过滤（javascript、alert、document）等敏感标签</li>
<li>Common::函数名，函数逻辑在app/protected/class/Common.php文件中</li>
<li>Common::json($data),$data进行json编码</li>
<li>Common::request($url,$method,$params)。curl函数的封装</li>
<li>Common::fileGetContents($url,$method,$params)。file_get_contents函数的封装</li>
<li>Common::encrypyData($data);加密函数</li>
<li>Common::decrypyData($data);解密函数</li>
<li>$this->renderc("模板文件路径", '传递给模板的数据');<pre>$this->renderc("admin/worker/index", $data);</pre></li>
<li>Doo::conf()->APP_URL 获取常量配置
	<ul>
		<li>APP_URL项目根目录</li>
		<li>CACHE_EXPIRE-缓存过期时间</li>
		<li>LOG_DIR 日志文件目录</li>
		<li>CDN_* CDN相关配置</li>
		<li>AWS_S3_* AWS相关配置</li>
		<li>BASE_PATH dooframework目录</li>
		<li>更多常量配置见开发环境app/protected/config/dev和生产环境app/protected/config/prod</li>
	</ul>
</li>
<li>Doo::loadClass('class文件');加载app\protected下的class文件</li>
<li>Doo::loadClassWithFolder('classname', 'folder');加载指定文件夹下的class文件</li>
<li>Doo::loadController("Controller文件");加载app\protected\controller下的controller文件</li>
<li>Doo::loadControllerAt('classname','moduleFolder')加载指定模块文件夹下的controller文件</li>
<li>Doo::loadModel('GameActModel');加载app\protected\model下的model文件</li>
<li>Doo::loadModelAt('classname','moduleFolder')加载指定模块文件夹下的Model文件</li>
<li>Doo::loadHelper('helper类路径')，加载常用的辅助函数类文件</li>
</ul>



