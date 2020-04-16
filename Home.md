# 后台接口文档
## 1 车辆管理
### 1.1 产品管理
#### 1.1.1添加一条数据
- 路径
/product/addOne
- 内容
```json
{
	"productName": "car_low",
	"productType": "中云智.巡",
	"category": "直连设备",
	"net": "wifi",
	"vender": "中云智车",
	"addr": "重庆",
	"postcode": "404300",
	"contacts": "张三",
	"venderPhone": "88888888",
	"brand": "www.duo.com",
	"desp": "very good",
	"keyboarder": "李四",
	"keyboarderPhone": "66666666",
}
```