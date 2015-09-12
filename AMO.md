### Mozilla Valid Application Versions

Код для быстрого выдирания последних версий продуктов на странице [Valid Application Versions](https://addons.mozilla.org/en-US/firefox/pages/appversions/):


```javascript
var rx = /<h3[\s\S]+?<img[^>]+>[\s\r\n]+([^<>\r\n]+)[\s\S]+?<code>(.+?)<\/code>[\s\S]+?Versions[\s\S]+?<code>(.+?)<\/code>/ig;
var res = null;
var app_versions=[];
var lastversions=[]
while (res = rx.exec(document.body.innerHTML)){
   var info = [res[1],res[2],res[3].split(/\s*,\s*/)];
   app_versions.push([res[1],res[2],res[3].split(/\s*,\s*/)])
   lastversions.push([info[1],info[2][info[2].length-1], info[0]].join('\t\t'))
};

//console.log(JSON.stringify(app_versions,'','   ')); // вывести JSON со списком всех версий продуктов
console.log('Last versions:\n'+lastversions.join('\n'));
```

В результате получаем в консоли нечто подобное:
```
Last versions:
{ec8030f7-c20a-464f-9b0e-13a3a9e97384}		44.0		Firefox
{3550f703-e582-4d05-9a08-453d09bdfdc6}		44.0		Thunderbird
{aa3c5121-dab2-40e2-81ca-7ea25febc110}		44.0		Firefox for Android
{a23983c0-fd0e-11dc-95ff-0800200c9a66}		40.0		Mobile
{92650c4d-4b8e-4d2a-b7eb-24ecf4f6b63a}		2.39		SeaMonkey
```