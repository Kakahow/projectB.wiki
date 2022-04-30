# 一、目標
* 能使Hook被懸吊在Trolley下方，模擬真實塔吊情形
[<img width="1396"  src="https://user-images.githubusercontent.com/101856449/166105612-91ad32a2-b43c-45df-83c6-66e126665c32.png">](https://youtu.be/xFOzMwB_L3M)
# 二、內容
## 1.建立連接的Joint
* 在Trolley Entity中建立兩個連接Trolley與Hook的Configurable Joint(以下圖片說明以Joint1為例) 
* 設定各項對於Joint的限制(linearlimit、angularlimit等等)
<img width="600" src="https://user-images.githubusercontent.com/101856449/166104717-34101a67-edad-4303-b74c-bda14d2e8513.png">

* 接著設定Joint1在Trolley上的位置以及連接Hook的位置
<img width="600" src="https://user-images.githubusercontent.com/101856449/166104810-b817789d-dd4e-41cf-9c53-b73da63db9bb.png">

(以上的座標值都是在試過許多遍之後定下來的值)
* 用Q、E按鍵控制Joint長度達到使Hook上升和下降的效果
<img width="600" src="https://user-images.githubusercontent.com/101856449/166104915-b89498bf-4299-4d10-8863-d237c5b27c63.png">

## 2.建立Cable使Joint連接的兩個點視覺化，模擬塔吊的纜繩
* 在Trolley下方加上兩個Cable的子物件
<img width="500" src="https://user-images.githubusercontent.com/101856449/166105243-6138773d-9b44-44f2-9be0-f32ea75db23a.png">

* 接著在物件中加上Line Renderer並調整粗細
<img width="500" src="https://user-images.githubusercontent.com/101856449/166105279-0a699f23-3460-4e10-9dea-6d502470903f.png">

* 分別寫兩個Update Cable的程式，並設定Line Renderer頭尾梁端的座標
<img width="600" src="https://user-images.githubusercontent.com/101856449/166105387-4c9ba7b1-9a7d-4b04-bcb5-bd232d1edffa.png">

由於尾端的座標是取用Hook物件的相對座標，因此Cable尾端連接的位置會是固定的，在Joint伸長時，Cable也會跟著伸長

## 完成




