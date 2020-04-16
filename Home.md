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
- respons
int