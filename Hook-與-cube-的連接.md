# 一、目標
* 模擬實際吊裝貨物時的吊裝狀況，希望能在cube的對角線上掛上joint並運用cable去視覺化
[![889AEF9F-AA85-414D-9393-8D15B000416A](https://user-images.githubusercontent.com/101797857/166104160-fd485946-5ef4-4e54-b267-5e1c00ead1a8.png)](https://youtu.be/eNSJP7qTlik)

# 二、內容
## 1. 在之前lab的基礎上再增加一個joint並修改joint的connectedanchor和anchor的位置。
![1FD14EE7-9874-4080-9912-D084D605C51E](https://user-images.githubusercontent.com/101797857/166103977-a6f8e1ac-6d2b-478e-b120-a863e54d4457.jpeg)

## 2. 改變cable的位置
* 先取得被連接物的子物件local位置
* 給定其相對座標
* 依其父物件轉換為世界座標
* 設定位置
![96D35197-6406-426E-92E8-7110D5053BE1](https://user-images.githubusercontent.com/101797857/166104004-73bec312-4861-47ed-928f-2720c95c3d6e.jpeg)

# 完成