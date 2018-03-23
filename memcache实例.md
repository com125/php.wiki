<?php
namespace app\index\controller;

use think\Db;
use think\Controller;
//白日梦想家

class Index extends Controller
{
    public function index()
    {
    	$memcache = memcache_connect('localhost',11211) or die('memcache服务未启动或链接端口不正确');
    	$data = $memcache->get('province');
    	if(!$data){
    		echo 1;
    		$data = $this->set_memcache_data($memcache);
    	}
    	 // 	echo '<pre>';
    	// print_r($data);
    	// echo '</pre>';
    	// 	exit;
    	$this->assign('data',$data);
    	return View();
    }
    //封装的方法
    protected function set_memcache_data($mc){
    	$data = Db::table('rc_district')->field('district_id as id,district as name,pid,level')->select();
    	unset($data[0]);
    	$prc =array();
    	foreach ($data as $k => $v) {
    		if($v['level'] == '1'){$prc['province'][] = $data[$k];}
    		if($v['level'] == '2'){$prc['city'][] = $data[$k];}
    		if($v['level'] == '3'){$prc['area'][] = $data[$k];}
    	}
    	$mc->set('province',$prc['province']);
		$mc->set('city',$prc['city']);
		$mc->set('area',$prc['area']);
		return $mc->get('province');
    }
    //这是ajax接收的方法
    public function memcache_data(){
    	if(!isset($_POST['value']))return;
    	$memcache = memcache_connect('localhost',11211);
		if($_POST['value']=='city')return json_encode($memcache->get('city'));
		if($_POST['value']=='area')return json_encode($memcache->get('area'));
    	// echo '<pre>';
    	// print_r($data);
    	// echo '</pre>';
    }
}
?>
----------------------------------------------下面是HTML的代码
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>memcache省市区联动</title>
	<script src="/static/js/baidu_jquery.min.js"></script>
	<style>
		select{
			padding:10px;
			font:bold 24px 微软雅黑;
		}
	</style>
</head>
<body>
	<select name="" id="province">
		<option value="">请选择</option>
		{volist name="data" id="d"}
			<option value="{$d.id}">{$d.name}</option>
		{/volist}
	</select>
	<select name="" id="city">
		<option value="">请选择</option>
	</select>
	<select name="" id="area">
		<option value="">请选择</option>
	</select>
</body>
</html>
<script>
    //绑定 省市 的change 当前值发生改变的时候 触发该事件  
	$('#province,#city').bind('change',function(){
		// console.log(1);
         //这个是Think模板引擎 在静态页面调用函数 url获取AJAX需要发送请求的页面
		var url = '{:url("Index/memcache_data")}';
		var this_obj = $(this);

		// console.log(this_obj.attr('id'));
		if(this_obj.val() == ''){
			return false;
		}
		var transmit = '';
		if(this_obj.attr('id') =='province'){
			// console.log('c');
			transmit = 'city';
		}else{
			transmit = 'area';
		}
		$('#'+transmit+' option:not(:first)').remove();
		var frame = '';
		post_set(url,transmit,function(data){
			// console.log(data);
			var json_city = $.parseJSON(data);
			$.each(json_city,function(index, el) {
				// console.log(el);
				if(el.pid == this_obj.val()){
					// console.log(el.id+''+el.name);
					frame+='<option value="'+el.id+'">'+el.name+'</option>';
				}
			});
		// console.log(frame);
			$('#'+transmit).append(frame);
		});
			// console.log();
	});
     //回调函数
	function post_set(url,$name,$method){
		$.post(url, {'value':$name}, function(data, textStatus, xhr) {
			$method(data,textStatus,xhr);
		});
	}
</script>