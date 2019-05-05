# Api 接口统一格式助手

## 使用方式
* 用于返回统一格式
* 使用的模式三种
    * Trait方式引入 Jsyqw\Utils\Traits\Results
    * 面板方式引入 Jsyqw\Utils\Facades\Results  参考laravel的面板设计
    * 对象方式引入 new Jsyqw\Utils\Results
*  返回结果默认格式定义如下  
```php

   //默认返回的消息
    protected static $defaultMsgList = [
        //成功
        0 =>    '操作成功',
        //1001 - 1999 客户端引起的错误
        1002 => '非法请求',//（post & get 请求不正确）
        1003 => '参数错误',//具体是什么参数错误，可以在返回的时候输入msg参数
        1004 => '签名无效',//--基类
        1005 => '认证错误',//token 无效--基类
        1006 => '请求无效',//（时间校验失败）--基类

        //2000 - 2999 服务器的业务交互的错误提示
        2000 => '服务器繁忙',    //服务器返回友好提示
        2001 => '未知错误',
        2002 => '没有更多数据了',//（针对列表式加载更多）
        2003 => '暂无数据',//数据不存在

        //3001 - 4000 服务器错误（用户自定义的错误，都应该在这个段）
        3001 => '服务器处理异常',
    ];

```
* 调用方法
```php

    Jsyqw\Utils\Facades\Results::returnJson($array = null);
    
    Jsyqw\Utils\Facades\Results::success($data = [], $msg = '', $params = []);
    
    Jsyqw\Utils\Facades\Results::paramsError($msg = '', $params = []);
    
    Jsyqw\Utils\Facades\Results::error($msg = '', $code = 2000, $params = []);
    
    Jsyqw\Utils\Facades\Results::authError($params = []);
    
    Jsyqw\Utils\Facades\Results::setCode($code);
    
    Jsyqw\Utils\Facades\Results::setMsg($msg = '');
    
    //返回格式： 
    [
        'code' => 0,
        'msg'  => '',
        'data' => [],
        'time' => 0
    ]
    
```