## API定义

### tradingos.advertiser.get 获取客户信息(GET) 

#### 系统级别输入参数

|名称|类型|是否必须|描述|
|:---|:---|:-------:|:---|
| _method  | string |Y| API接口名称：tradingos.advertiser.get|
|_appkey|	string|	Y|	每个应用对应的唯一Key值	|	
|_sign|	string|	Y|	 签名，签名根据签名算法依赖secretkey和访问url计算获得,参考签名[算法](open-api-auth)	|	
|_uid|	long|	Y|	本次操作提交所用到的用户ID	|
|_version|	string|	N|	API协议版本，默认为最新版本，可选值:1.0	|	
|_format|	string|	N|	可选，指定响应格式，默认为json，目前支持格式为json、xml	|


#### 应用级输入参数

|名称 |	类型 |	是否必须|	示例值|	默认值|	描述|
|:--  |:--   |  :-----:    |   :--   |    :--|  :--|
|advertiser_id|	long|	Y|	|	|广告主ID|		
							
							
#### 返回结果

|名称|	类型|	是否必须|	示例值|	描述|
|:--  |:--   |  :-----: |   :--   |  :--|
|results|[advertiser](advertiser)|	Y|	|广告主|			
|status	|int|	Y|		|[状态码](api_status_code)|			
|errors	|string[]|	N|		|错误信息|	

#### 请求示例
http://192.168.21.167:7082/router?_method=tradingos.advertiser.get&_version=1.0&_format=json&advertiser_id=1&_sign=8a8429df5d3117d585783ef9e4e5063a&_appkey=test

#### 返回示例（json）
```
{
  "status" : 200,
  "results" : {
    "status" : 1,
    "advertiser_id" : 1,
    "advertiser_name" : "广告主名称",
    "short_name" : "广告主",
    "account_id" : 0,
    "web_url" : "http://baidu.com",
    "organization_code" : "code001",
    "industry_id" : 1,
    "tags" : "汽车",
    "remark" : "简单说明",
    "source" : 1,
    "audit_status" : 2048,
    "qualification" : [ ],
    "create_time" : "2014-09-24 00:59:00",
    "create_user" : 0,
    "last_changed" : "2015-03-10 17:37:50",
    "last_changed_user" : 0,
    "advertiser_type" : 0,
    "pre_status" : 2,
    "standard_id" : 1006517
  }
}
```

### tradingos.advertiser.create:新建广告主(POST)

#### 系统级别输入参数

|名称|类型|是否必须|描述|
|:---|:---|:-------:|:---|
| _method  | string |Y| API接口名称：tradingos.advertiser.create|
|_appkey|	string|	Y|	每个应用对应的唯一Key值	|			
|_sign|	string|	Y|	 签名，签名根据签名算法依赖secretkey和访问url计算获得,参考签名[算法](open-api-auth)	|			
|_uid|	long|	Y|	本次操作提交所用到的用户ID			|			|
|_version|	string|	N|	API协议版本，默认为最新版本，可选值:1.0			|	
|_format|	string|	N|	可选，指定响应格式，默认为json，目前支持格式为json、xml		|


#### 应用级输入参数

|名称 |	类型 |	是否必须|	示例值|	默认值|	描述|
|:--  |:--   |  :-----:    |   :--   |    :--|  :--|
|advertiser_name|string|Y|||广告主主体资质名称|
|short_name|string|Y|||广告主昵称|
|web_url|string|Y|||广告主网站地址（来源为DMP时，非必填）|
|organization_code|string|N|||组织机构代码证编号|
|industry_id|int|Y|||行业|
|tags|string|N|||标签|
|remark|string|N|||备注|
|qualification|[adv_qualification[]](adv_qualifition)|N|||资质文件|
|source|int|Y|||来源（1：tos，2：dmp，3：sem）|	
|advertiser_type|int|N|||广告主类型（代理/直客）|	
							
							
#### 返回结果

|名称|	类型|	是否必须|	示例值|	描述|
|:--  |:--   |  :-----: |   :--   |  :--|
|results|advertiser|	Y|	|广告主|			
|status	|int|	Y|		|[状态码](api_status_code)|			
|errors	|string[]|	N|		|错误信息|	
	
#### 请求示例
http://192.168.21.167:7082/router?_method=tradingos.advertiser.create&_version=1.0&_format=json&_sign=d24a150907aecf6f6c8f73a05c2cc933&_appkey=test
```
   {
	"advertiser_name" : "广告主名称",
    "short_name" : "广告主",
    "web_url" : "http://baidu.com",
    "organization_code" : "code001",
    "industry_id" : 1,
    "tags" : "汽车",
    "remark" : "简单说明",
    "source" : 1,
	
   }
```
#### 返回示例（json）
```
{
 "status":200,
 "results":{
   "status" : 1,
    "advertiser_id" : 1,
    "advertiser_name" : "广告主名称",
    "short_name" : "广告主",
    "account_id" : 0,
    "web_url" : "http://baidu.com",
    "organization_code" : "code001",
    "industry_id" : 1,
    "tags" : "汽车",
    "remark" : "简单说明",
    "source" : 1,
    "audit_status" : 2048,
    "qualification" : [ ],
    "create_time" : "2014-09-24 00:59:00",
    "create_user" : 0,
    "last_changed" : "2015-03-10 17:37:50",
    "last_changed_user" : 0,
    "advertiser_type" : 0,
    "pre_status" : 2,
    "standard_id" : 1006517
  }
}
```
**tradingos.advertiser.query:检索广告主** 

*系统级别输入参数*

|名称|类型|是否必须|描述|
|:---|:---|:-------:|:---|
| _method  | string |Y| API接口名称：tradingos.advertiser.query|
|_appkey|	string|	Y|	每个应用对应的唯一Key值	|			
|_sign|	string|	Y|	 签名，签名根据签名算法依赖secretkey和访问url计算获得,参考签名[算法](open-api-auth)	|			
|_uid|	long|	Y|	本次操作提交所用到的用户ID			|			|
|_version|	string|	N|	API协议版本，默认为最新版本，可选值:1.0			|	
|_format|	string|	N|	可选，指定响应格式，默认为json，目前支持格式为json、xml		|


*应用级输入参数*

|名称 |	类型 |	是否必须|	示例值|	默认值|	描述|
|:--  |:--   |  :-----:    |   :--   |    :--|  :--|
|filter|string|	N|"advertiser_name=='Available'"|""|可以用表达式限制查询返回的结果（例如：filter=advertiser_name=='Available' 将结果限制为具有 advertiser_name 属性且此属性值为 Available 的实体）。|
|select|	string|	N|"id,advertiser_name"|""|指定要返回的实体的属性子集|	
|page_size|	int|	N|10|10|指定返回记录的数量|	
|page_number|	int|	N|1|1|指定返回记录的开始位置|	
|orderby|	string|	N|"advertiser_id:asc"|"advertiser_id:asc"|指定返回结果按照哪个属性排序|		
							
							
*返回结果*

|名称|	类型|	是否必须|	示例值|	描述|
|:--  |:--   |  :-----: |   :--   |  :--|
|results|[advertiser](advertiser)[]|	Y|	|广告主列表|
|paging|paging|	Y|	|分页信息|			
|status	|int|	Y|		|[状态码](api_status_code)|			
|errors	|string[]|	N|		|错误信息|	
	
*请求示例*

http://192.168.21.167:7082/router?_method=tradingos.advertiser.query&_version=1.0&_format=json&filter=short_name==*test*&sort=advertiser_name:asc&_sign=ab7eb010f2211ea2fbcec1ced146e6a0&_appkey=test

*返回示例（json）*
```
{
  "status" : 200,
  "results" : [ {
    "status" : 1,
    "advertiser_id" : 1008407,
    "advertiser_name" : "test",
    "short_name" : "test",
    "account_id" : 0,
    "web_url" : "www.baidu.com",
    "organization_code" : "",
    "industry_id" : 1,
    "tags" : "",
    "remark" : "",
    "source" : 2,
    "audit_status" : 0,
    "create_time" : "2015-02-05 16:03:19",
    "create_user" : 0,
    "last_changed" : "2015-02-05 16:04:19",
    "last_changed_user" : 0,
    "advertiser_type" : 1,
    "pre_status" : 0,
    "standard_id" : 0
  }, {
    "status" : 1,
    "advertiser_id" : 1001421137312026000,
    "advertiser_name" : "test100",
    "short_name" : "test100",
    "account_id" : 0,
    "web_url" : "www.baidu.com",
    "organization_code" : "test100",
    "industry_id" : 12,
    "tags" : "",
    "remark" : "test100",
    "source" : 1,
    "audit_status" : 0,
    "create_time" : "2015-01-13 16:21:52",
    "create_user" : 0,
    "last_changed" : "2015-03-12 14:24:16",
    "last_changed_user" : 0,
    "advertiser_type" : 0,
    "pre_status" : 1,
    "standard_id" : 0
  }, {
    "status" : 1,
    "advertiser_id" : 1001421137355927000,
    "advertiser_name" : "test10011",
    "short_name" : "test10011",
    "account_id" : 0,
    "web_url" : "www.baidu.com",
    "organization_code" : "test10011",
    "industry_id" : 12,
    "tags" : "",
    "remark" : "test10011",
    "source" : 1,
    "audit_status" : 0,
    "qualification" : [ {
      "id" : 10027960,
      "advertiserId" : 1001421137355927000,
      "qualification_type" : 1,
      "qualification_file" : "http://192.168.21.107:8804/tos/menlo/advertiser/1426131160357_56578.JPEG"
    }, {
      "id" : 10027961,
      "advertiserId" : 1001421137355927000,
      "qualification_type" : 2,
      "qualification_file" : "http://192.168.21.107:8804/tos/menlo/advertiser/1426131160941_38029.JPEG"
    }, {
      "id" : 10027962,
      "advertiserId" : 1001421137355927000,
      "qualification_type" : 3,
      "qualification_file" : "http://192.168.21.107:8804/tos/menlo/advertiser/1426131161135_35988.JPEG"
    }, {
      "id" : 10027963,
      "advertiserId" : 1001421137355927000,
      "qualification_type" : 4,
      "qualification_file" : "http://192.168.21.107:8804/tos/menlo/advertiser/1426131161319_8984.JPEG"
    } ],
    "create_time" : "2015-01-13 16:22:36",
    "create_user" : 0,
    "last_changed" : "2015-03-13 10:47:20",
    "last_changed_user" : 0,
    "advertiser_type" : 0,
    "pre_status" : 1,
    "standard_id" : 10022833
  }, {
    "status" : 1,
    "advertiser_id" : 1002,
    "advertiser_name" : "test101",
    "short_name" : "test101",
    "account_id" : 0,
    "web_url" : "www.baidu.com",
    "organization_code" : "test101",
    "industry_id" : 14,
    "tags" : "",
    "remark" : "test101",
    "source" : 1,
    "audit_status" : 0,
    "create_time" : "2015-01-13 17:27:51",
    "create_user" : 0,
    "last_changed" : "2015-01-13 17:28:51",
    "last_changed_user" : 0,
    "advertiser_type" : 0,
    "pre_status" : 0,
    "standard_id" : 0
  }, {
    "status" : 1,
    "advertiser_id" : 1004,
    "advertiser_name" : "test1011",
    "short_name" : "test1011",
    "account_id" : 0,
    "web_url" : "www.baidu.com",
    "organization_code" : "test1011",
    "industry_id" : 12,
    "tags" : "",
    "remark" : "test1011",
    "source" : 1,
    "audit_status" : 0,
    "create_time" : "2015-01-13 17:29:02",
    "create_user" : 0,
    "last_changed" : "2015-01-13 17:30:02",
    "last_changed_user" : 0,
    "advertiser_type" : 0,
    "pre_status" : 0,
    "standard_id" : 0
  }, {
    "status" : 1,
    "advertiser_id" : 1001421139392584000,
    "advertiser_name" : "test111",
    "short_name" : "test111dfasfdas",
    "account_id" : 0,
    "web_url" : "www.baidu.com",
    "organization_code" : "test111",
    "industry_id" : 1001,
    "tags" : "",
    "remark" : "",
    "source" : 1,
    "audit_status" : 0,
    "qualification" : [ {
      "id" : 10011323,
      "advertiserId" : 1001421139392584000,
      "qualification_type" : 1,
      "qualification_file" : "http://192.168.21.107:8804/tos/menlo/advertiser/1427112306855_60058.jpg"
    }, {
      "id" : 10026547,
      "advertiserId" : 1001421139392584000,
      "qualification_type" : 2,
      "qualification_file" : "http://192.168.21.107:8804/tos/menlo/advertiser/1426060138377_23909.jpg"
    }, {
      "id" : 10026548,
      "advertiserId" : 1001421139392584000,
      "qualification_type" : 3,
      "qualification_file" : "http://192.168.21.107:8804/tos/menlo/advertiser/1426060139599_47880.jpg"
    }, {
      "id" : 10026549,
      "advertiserId" : 1001421139392584000,
      "qualification_type" : 4,
      "qualification_file" : "http://192.168.21.107:8804/tos/menlo/advertiser/1426060140348_83732.jpg"
    } ],
    "create_time" : "2015-01-13 16:56:32",
    "create_user" : 0,
    "last_changed" : "2015-03-27 12:20:01",
    "last_changed_user" : 0,
    "advertiser_type" : 0,
    "pre_status" : 1,
    "standard_id" : 10028744
  }, {
    "status" : 1,
    "advertiser_id" : 10056427,
    "advertiser_name" : "test111",
    "short_name" : "test111",
    "account_id" : 0,
    "web_url" : "www.baidu.com",
    "organization_code" : "",
    "industry_id" : 1301,
    "tags" : "",
    "remark" : "",
    "source" : 1,
    "audit_status" : 0,
    "create_time" : "2015-03-24 21:00:06",
    "create_user" : 0,
    "last_changed" : "2015-03-24 21:01:31",
    "last_changed_user" : 0,
    "advertiser_type" : 0,
    "pre_status" : 0,
    "standard_id" : 0
  }, {
    "status" : 1,
    "advertiser_id" : 1007547,
    "advertiser_name" : "TEST123456789",
    "short_name" : "TEST1234567890",
    "account_id" : 0,
    "web_url" : "www.baidu.com",
    "organization_code" : "",
    "industry_id" : 1,
    "tags" : "",
    "remark" : "",
    "source" : 2,
    "audit_status" : 0,
    "create_time" : "2015-02-04 15:21:12",
    "create_user" : 0,
    "last_changed" : "2015-02-04 16:53:22",
    "last_changed_user" : 0,
    "advertiser_type" : 1,
    "pre_status" : 0,
    "standard_id" : 0
  }, {
    "status" : 1,
    "advertiser_id" : 1419243176554000,
    "advertiser_name" : "test_011",
    "short_name" : "test_01111",
    "account_id" : 0,
    "web_url" : "www.baidu.com",
    "organization_code" : "test_0111",
    "industry_id" : 13,
    "tags" : "",
    "remark" : "test_0111",
    "source" : 1,
    "audit_status" : 0,
    "create_time" : "2014-12-22 18:14:58",
    "create_user" : 0,
    "last_changed" : "2015-03-12 14:25:09",
    "last_changed_user" : 0,
    "advertiser_type" : 0,
    "pre_status" : 1,
    "standard_id" : 0
  }, {
    "status" : 1,
    "advertiser_id" : 100368,
    "advertiser_name" : "test客户管理保存是否通过",
    "short_name" : "test客户管理保存是否通过",
    "account_id" : 0,
    "web_url" : "www.dmp.com",
    "organization_code" : "",
    "industry_id" : 1,
    "tags" : "",
    "remark" : "",
    "source" : 2,
    "audit_status" : 0,
    "create_time" : "2015-03-06 17:20:58",
    "create_user" : 1008000,
    "last_changed" : "2015-03-06 17:21:58",
    "last_changed_user" : 1008000,
    "advertiser_type" : 1,
    "pre_status" : 0,
    "standard_id" : 0
  } ],
  "paging" : {
    "page_number" : 1,
    "page_size" : 10,
    "page_count" : 2,
    "total_count" : 12,
    "has_prev_page" : false,
    "has_next_page" : true,
    "is_first_page" : true,
    "is_last_page" : false
  }
}
```