# Using tech(使用技術)
* PHP: サーバーサイド(レンタルサーバー): Server side programing in rental server that i am using.
* JavaScript: Client side. [Gogoole Maps API](https://cloud.google.com/maps-platform/?hl=ja&utm_source=google&utm_medium=cpc&utm_campaign=FY18-Q2-global-demandgen-paidsearchonnetworkhouseads-cs-maps_contactsal_saf&utm_content=text-ad-none-none-DEV_c-CRE_320617583949-ADGP_Hybrid+%7C+AW+SEM+%7C+BKWS+~+Google+Maps+Platform+EXA-KWID_43700039913979220-kwd-436368166750-userloc_1009033&utm_term=KW_google%20maps%20platform-ST_google+maps+platform&gclid=CjwKCAjwx_boBRA9EiwA4kIELo_h961oql_VGox-TM0Hpqi0Sb4NFwzzTKRGNueStGwUk21GmgimRhoCnjcQAvD_BwE) and [XHTMLHttpRequest](https://developer.mozilla.org/ja/docs/Web/Guide/AJAX/Getting_Started).

### sample code
<XMLHttpRequest>
<pre>
/** XMLHttpRequest作成 */
function createXmlHttpRequest() {
    console.log("init httpRequest");
    xhr = new XMLHttpRequest();
    return xhr;
}
/** セットしたデータをPHPに送信する */
function postData() {
    ajaxGet();
}
/** レスポンスを取得するときの実装 */
function recieveResponse() {
    if (xhr.readyState === XMLHttpRequest.DONE) {
        if (xhr.status === 200) {
            alert(xhr.responseText);
        } else {
            alert('リクエストに問題が発生しました');
        }
    }
}
/** Ajax送信処理(未実装) */
function ajaxPost() {
}

/** Ajax送信 */
function ajaxGet() {
　　console.log(xhr);
　　xhr.open('GET', 'https://zenryokuservice.com/tools/maps/InsertMapInfo.php?param=test', true);
　　xhr.setRequestHeader('Content-Type', 'application/x-www-form-urlencoded');
　　xhr.onreadystatechange = recieveResponse;
　　xhr.send();
}
</pre>
<PHP: Server program>
<pre>
&lt;?php
/** エンコード */
header("Content-Type: text/html; charset=UTF-8");
ini_set('display_errors', "On");
/** 日付の設定 */
date_default_timezone_set('Asia/Tokyo');

$req = $_POST['param'];
$img = $_FILE['file'];

if (isEmpty($req) {
    $req = $_GET['param'];
    $res = "レスポンス";
}

var_dump($req);
?&gt;
</pre>
## How to use
1. [Sample of using Google Maps API](https://zenryokuservice.com/wp/2019/06/26/js-googlemaps-api-%E3%80%9C%E3%82%AA%E3%83%AA%E3%82%B8%E3%83%8A%E3%83%AB%E3%83%BB%E3%83%87%E3%83%BC%E3%82%BF%E3%83%9E%E3%83%83%E3%83%97%E3%82%92%E4%BD%9C%E3%82%8D%E3%81%86%E3%80%9C/): 試しに使ってみました。今回のサンプル画面の作成時に記載した記事です。

2. [How to add overlay to map(マップにオーバーレイを追加)](https://zenryokuservice.com/wp/2019/06/30/google-maps-api-%E3%80%9C%E5%9C%B0%E5%9B%B3%E3%81%AB%E3%82%AA%E3%83%BC%E3%83%90%E3%83%BC%E3%83%AC%E3%82%A4%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%99%E3%82%8B%E3%80%9C/): 表示したマップにオーバーレイを追加しました。
