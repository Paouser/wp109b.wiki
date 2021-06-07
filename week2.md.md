1. 圖檔
   * <img src="    .jpg" width=" " height=" ">
   * 若找不到圖檔可以用<img src="    .jpg" alt=" (文字敘述) ">
   * 圖片加上超連結 <a href="網址"> <img src=" 圖片.gif" alt="HTML tutorial"> </a>
     * 部分圖片連結<map name="workmap">
                * <area shapr="rect" coords="X座標,Y座標,X2座標,Y2座標" alt="Computer" href="網址">  </map>
2. 顏色
   * <style="color:#000000;> or <style="color:red;">
     * 顏色表示 #(十六進位) : rgb(十進位,  ,  ) : hsl(圓半徑,彩度%,亮度%) : rgba(十進位,  ,  ,透明度)
   * 背景顏色 <style="background-color: (顏色) ;">
   * 邊線顏色 <style="border: (邊線大小) px solid (顏色);">
   * 邊線樣式 <solid (實線); dotted(虛線); dashed(粗虛線);>
3. 文字
   * 文字提示  <p title=" (文字提示) "> 主要文字</p>
   * 文字大小  <h1 style="font-size: (數字)px;">
   * 換行  <p> 第一行 </p>     <p> 第二行 </p> ///// <p> 第一行 <br> 第二行 </br> </p> ///// 不要格式化<pre>   </pre>
   * 水平線 <hr/>
   * 文字對齊 <style="text-align:center;">靠中間對齊 <style="twxt-align:right;">靠右對齊
   * 強調 <strong> OR  <em>
   * 斜體 <i>
   * 標記文字 <mark>
   * 插入字體 <ins>
   * 下標 <sub>
   * 上標 <sup>
   * 刪除線 <del>
   * 註解 <!--      -->
4.全部套用
   * <head>   <style>  body {......}; h1 {......}; p {......}; </style>  </head>
5.連結
   * 新視窗<a href="網址" target="_blank"> (新視窗) !</a>
   * 原本視窗<a href="網址"</a>
   * 根目錄 <a href="/css/default.asp">CSS Tutorial </a>
   * 相對路徑<a href="../css/default.asp">CSS Tutorial </a>
6.表格
   * 基礎表格 <tr> <td> 1-1 </td> <td> 1-2 </td> </tr> <tr> <td> 2-1 </td> <td> 2-2 </td> </tr>
   * <tr> 行 </tr> ; <td> 列 </td>
   * 列表 <ul> <li> 無順序 </li> </ul> ; <ol> <li> 有順序 </li> </ol>
   * <!DOCTYPE html>
<html>
<head>
<style>
table {
  font-family: arial, sans-serif;
  border-collapse: collapse;
  width: 100%;
}

td, th {
  border: 1px solid #dddddd;
  text-align: left;
  padding: 8px;
}

tr:nth-child(even) {
  background-color: #dddddd;
}
</style>
</head>
<body>

<h2>HTML Table</h2>

<table>
  <tr>
    <th>Company</th>
    <th>Contact</th>
    <th>Country</th>
  </tr>
  <tr>
    <td>Alfreds Futterkiste</td>
    <td>Maria Anders</td>
    <td>Germany</td>
  </tr>
  <tr>
    <td>Centro comercial Moctezuma</td>
    <td>Francisco Chang</td>
    <td>Mexico</td>
  </tr>
  <tr>
    <td>Ernst Handel</td>
    <td>Roland Mendel</td>
    <td>Austria</td>
  </tr>
  <tr>
    <td>Island Trading</td>
    <td>Helen Bennett</td>
    <td>UK</td>
  </tr>
  <tr>
    <td>Laughing Bacchus Winecellars</td>
    <td>Yoshi Tannamuri</td>
    <td>Canada</td>
  </tr>
  <tr>
    <td>Magazzini Alimentari Riuniti</td>
    <td>Giovanni Rovelli</td>
    <td>Italy</td>
  </tr>
</table>

</body>
</html>
7.選單
  * 可輸入式選單<input type="text"> </p>
  * 單選式按鈕式選單<input type="radio" id="名稱" name="選單名稱">
    * 選單名稱不同可以複選
  * 打勾式選單<input type ="checkbox" id="vehicle1>
    * <label for="vehicle1"> (可輸入名稱) </label> <br>
  * 送出結果 <input type="submit" value="送出">
  * 下拉式選單<select id="cars" name="caes">
    * <option value="第一個">名稱</option>
    * <option value="第二個">名稱</option>
    * <option value="預設" selected>名稱</option>
  * 較大輸入區塊<textarea name="名稱" rows="長度" cols"寬度" </textarea>
  * 可輸入式選取選單<input list="browsers" name="browser">
                   * <datalist id="browsers"> </datalist>   </input type="submit">
  * 預設按鈕
    <input type="button">
    <input type="checkbox">
    <input type="color">
    <input type="date">
    <input type="datetime-local">
    <input type="email">
    <input type="file">
    <input type="hidden">
    <input type="image">
    <input type="month">
    <input type="number">
    <input type="password">
    <input type="radio">
    <input type="range">
    <input type="reset">
    <input type="search">
    <input type="submit">
    <input type="tel">
    <input type="text">
    <input type="time">
    <input type="url">
    <input type="week">
8.按鈕
  * <button type="button" onclick="alert('按完按鈕出現字')">按鈕名稱</button>

