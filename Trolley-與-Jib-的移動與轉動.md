# 一、目標
* 建立可以轉動的吊臂(Jib)，以及隨著吊臂旋轉且可前後移動的Trolley

[<img width="1396" alt="截圖 2022-03-29 下午4 02 17" src="https://user-images.githubusercontent.com/101856449/166103427-7f9653e4-2afd-4025-9580-bae0db2aaf17.png">](https://youtu.be/sEWtRKzBuGA)
# 二、內容
## 1.能使Jib轉動且讓Trolley連接在Jib上
* 建立一個Crane Entity的C#檔案，掛在Jib上，在這裡建構讓Jib轉動的程式
* 將Trolley設置為Jib的子物件，使其在Jib轉動時隨之一起轉動
<img width="400" alt="截圖 2022-03-30 上午11 01 44" src="https://user-images.githubusercontent.com/101856449/166103810-8859b7f2-ad92-4852-abb6-d2ab343b4f24.png">

* 讓Jib在我們按住左右方向鍵時能轉動
<img width="520" src="https://user-images.githubusercontent.com/101856449/166103917-294264d6-a889-448f-b959-6cc9c2f0917f.png">

## 2.使Trolley能夠前後移動
* 建立一個Trolley Entity的C#檔案，掛在Trolley上，在這裡建構讓Trolley前後移動的程式
* 讓Trolley在我們按住前後方向鍵時能前後移動
<img width="520" src="https://user-images.githubusercontent.com/101856449/166104099-d5b12a4c-082c-4b55-bfc5-e9d39f1f5dab.png">

* 建立一個計數器(counter)，限制Trolley的移動範圍
* 在數字達到上限時(如：前進到最遠端後)，使Trolley只能往回走
<img width="520" src="https://user-images.githubusercontent.com/101856449/166104284-e4edc7c1-dc4e-45cd-a188-f3ba1f43a725.png">

## 完成


