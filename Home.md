# 后台接口文档
## 1 车辆管理
### 1.1 产品管理
#### 1.1.1添加一条数据
- 路径
/product/addOne
- request方法
post
- request内容
```json
{
	"productName": "car_low",               //String,产品名称
	"productType": "中云智.巡",              //String,产品类型
	"category": "直连设备",                  //String，所属品类
	"net": "wifi",                          //String,联网方式
	"vender": "中云智车",                    //String,生产厂商
	"addr": "重庆",                          //String,邮寄地址
	"postcode": "404300",                    //String,邮政编码
	"contacts": "张三",                      //String,厂家联系人
	"venderPhone": "88888888",               //String,厂家联系方式
	"brand": "www.duo.com",                  //String,存储品牌商标(图片)的地址
	"desp": "very good",                     //String,产品描述/备注
	"keyboarder": "李四",                    //String,录入员
	"keyboarderPhone": "66666666"           //String,录入员联系方式
}
```
- response
int数值

#### 1.1.2查找一条数据
- 路径
/product/findOne
- request方法
get
- request参数
```
productId="1234"                 //产品id
```
-response
```json
{
	"id": 1,				//int,序列号
        "productId": "qw1235",                  //String,产品id
	"productName": "car_low",               //String,产品名称
	"productType": "中云智.巡",              //String,产品类型
	"category": "直连设备",                  //String，所属品类
	"net": "wifi",                          //String,联网方式
	"vender": "中云智车",                    //String,生产厂商
	"addr": "重庆",                          //String,邮寄地址
	"postcode": "404300",                    //String,邮政编码
	"contacts": "张三",                      //String,厂家联系人
	"venderPhone": "88888888",               //String,厂家联系方式
	"brand": "www.duo.com",                  //String,存储品牌商标(图片)的地址
	"desp": "very good",                     //String,产品描述/备注
	"keyboarder": "李四",                    //String,录入员
	"keyboarderPhone": "66666666"           //String,录入员联系方式
	"dateTime": "2020-04-15"		//String,录入日期
}
```

#### 1.1.3更新一条数据
- 路径
/product/updateOne
- request方法
post
- request内容
```json
{
    "code": 0,
    "msg": "success",
    "data":{
        "productId": "qw1235",                  //String,产品id
	"productName": "car_low",               //String,产品名称
	"productType": "中云智.巡",              //String,产品类型
	"category": "直连设备",                  //String，所属品类
	"net": "wifi",                          //String,联网方式
	"vender": "中云智车",                    //String,生产厂商
	"addr": "重庆",                          //String,邮寄地址
	"postcode": "404300",                    //String,邮政编码
	"contacts": "张三",                      //String,厂家联系人
	"venderPhone": "88888888",               //String,厂家联系方式
	"brand": "www.duo.com",                  //String,存储品牌商标(图片)的地址
	"desp": "very good",                     //String,产品描述/备注
	"keyboarder": "李四",                    //String,录入员
	"keyboarderPhone": "66666666"           //String,录入员联系方式
    }
}
```
- response
int数值
#### 1.1.4删除一条数据
- 路径
/product/deleteOne
- request方法
get
- request参数
```
productId="eeeeeet56"                       //String,产品id
```
- response
int数值
#### 1.1.5分页展示所有数据
- 路径
/product/findPage
- request方法
post
- request内容
```json
{
	"pageNum":1,          //int，显示第几页
	"pageSize":1,         //int，每页显示的数量
}

```
- response

```json
{
    "code": 0,
    "msg": "success",
    "data": {
        "pageNum": 1,                                  //int 当前的页数
        "pageSize": 1,                                 //int 当前页上的显示条数
        "totalSize": 12,                               //int 总共的条数
        "totalPages": 12,                              //int 总共的页数
        "content": [
            {
                "id": 1,				//int,序列号
                "productId": "qw1235",                  //String,产品id
	        "productName": "car_low",               //String,产品名称
	        "productType": "中云智.巡",              //String,产品类型
	        "category": "直连设备",                  //String，所属品类
	        "net": "wifi",                          //String,联网方式
	        "vender": "中云智车",                    //String,生产厂商
	        "addr": "重庆",                          //String,邮寄地址
	        "postcode": "404300",                    //String,邮政编码
	        "contacts": "张三",                      //String,厂家联系人
	        "venderPhone": "88888888",               //String,厂家联系方式
	        "brand": "www.duo.com",                  //String,存储品牌商标(图片)的地址
	        "desp": "very good",                     //String,产品描述/备注
	        "keyboarder": "李四",                    //String,录入员
	        "keyboarderPhone": "66666666"           //String,录入员联系方式
	        "dateTime": "2020-04-15"		//String,录入日期
            }
        ]
    }
}
```

#### 1.1.6分页展示所有数据
- 路径
/product/findByKeyword
- request方法
post
- request内容
```json
{
	"pageNum":1,          //int，显示第几页
	"pageSize":1,         //int，每页显示的数量
        "keyword":"lll"       //string,模糊查询关键字
}

```
- response

```json
{
    "code": 0,
    "msg": "success",
    "data": {
        "pageNum": 1,                                  //int 当前的页数
        "pageSize": 1,                                 //int 当前页上的显示条数
        "totalSize": 12,                               //int 总共的条数
        "totalPages": 12,                              //int 总共的页数
        "content": [
            {
                "id": 1,				//int,序列号
                "productId": "qw1235",                  //String,产品id
	        "productName": "car_low",               //String,产品名称
	        "productType": "中云智.巡",              //String,产品类型
	        "category": "直连设备",                  //String，所属品类
	        "net": "wifi",                          //String,联网方式
	        "vender": "中云智车",                    //String,生产厂商
	        "addr": "重庆",                          //String,邮寄地址
	        "postcode": "404300",                    //String,邮政编码
	        "contacts": "张三",                      //String,厂家联系人
	        "venderPhone": "88888888",               //String,厂家联系方式
	        "brand": "www.duo.com",                  //String,存储品牌商标(图片)的地址
	        "desp": "very good",                     //String,产品描述/备注
	        "keyboarder": "李四",                    //String,录入员
	        "keyboarderPhone": "66666666"           //String,录入员联系方式
	        "dateTime": "2020-04-15"		//String,录入日期
            }
        ]
    }
}
```