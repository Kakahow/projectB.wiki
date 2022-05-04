# 一、目標
* 建置開始、結束和遊戲規則顯示頁面，並在其中顯示目前已堆疊之Cube數量

# 二、內容
1. 起始畫面
* 建立名為mainmenu的scene，並在其中建立切換至遊戲畫面的Start按鈕與開啟彈出式視窗的Rule按鈕
* 建立menu的C#檔案，用來寫所有按鍵的功能
* 新增StartGame()的function來切換scene

![image](https://user-images.githubusercontent.com/101856449/166649796-9eb0bb28-8de8-4faa-9c2c-b721a76b79c8.png)


2. 遊戲規則頁面
* 在menu的script中，新增OpenRule()的funciton
* 創建一個新的Panel，作為main menu的子物件
* 在script中新增一個GameObject叫做Panel，將rule的Panel指派進去
* 在rule的Panel的中新增text來寫所有的功能以及規則
* 創立一個home按鈕來把這個Panel關掉
* 在menu的script中，新增CloseRule()的function
* 要記得在unity的Inspector中先把rule的Panel關掉，才不會一開始就跑出來

![image](https://user-images.githubusercontent.com/101856449/166649930-c6fbcac4-7bad-417c-afc3-74f1c7e01cbe.png)

3. 結束畫面及規則和堆疊數之顯示
* 建立名為endgame的新scene，並在其中建立顯示堆疊數之text與切換回起始畫面用的restart按鈕
* 建立名為endUI的script，用來管理所有結束畫面的UI
* 新增restart()的function用來切換scene
* 讀取之前存好的CubeCount並丟進text顯示 
![image](https://user-images.githubusercontent.com/101856449/166649629-7f935b24-28ea-4194-b69a-bc032f454600.png)

# 完成