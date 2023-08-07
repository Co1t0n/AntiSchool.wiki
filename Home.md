# AntiSchool
Please star this repo if you found any of these useful! We'll be adding more soon so start watching...
### iFrame Popup
A cool thing to help end internet censorship using iFrames, can stop the your school's spyware from focusing you onto tabs. Replace [LINK HERE] with a link to a website of your choice, must start with "https://" or "http://" though.
```js
javascript:var frame = document.createElement('iframe'); frame.src="[LINK HERE]"; frame.style.position="fixed"; frame.style.top="0%"; frame.style.right="0%";frame.style.height="100%";frame.style.width="100%"; frame.style.zIndex="100000"; document.body.appendChild(frame);
```
### About:Blank Embedder
Opens a new "about:blank" page and will embed the page you were at in it.
```js
javascript:(function(){var i, nd; function copyChildren(a,b){var i, nn; for(i=0;i<a.childNodes.length;++i) { nn = a.childNodes[i].cloneNode(true); if(nd.importNode) nn = nd.importNode(nn, true); b.appendChild(nn); } } nd=window.open().document; nd.open(); nd.close(); /*140681*/ copyChildren(document.getElementsByTagName("head")[0], nd.getElementsByTagName("head")[0]); copyChildren(document.body, nd.body);})();
```

### Tab Cloaker
Cloaks the current tab as the Canvas dashboard, made by Co1t0n! You can always change it to whatever you want to cloak it with.
```js
javascript:(function()%7B(function() %7B%0A    document.title %3D "Dashboard"%3B%0A    var link %3D document.querySelector("link%5Brel*%3D%27icon%27%5D") %7C%7C document.createElement(%27link%27)%3B%0A    link.type %3D %27image%2Fx-icon%27%3B%0A    link.rel %3D %27shortcut icon%27%3B%0A    link.href %3D %27https%3A%2F%2Faasd.instructure.com%2Ffavicon.ico%27%3B%0A    document.getElementsByTagName(%27head%27)%5B0%5D.appendChild(link)%3B%0A    alert(%27tab hidden! %27)%0A%7D)()%3B%7D)()%3B
```

### About:blank cloaker
 ```js
 javascript:(function(){let url = prompt("about:blank spoofer | what website do you want to spoof");win = window.open();win.document.body.style.margin = '0';win.document.body.style.height = '100vh';var iframe = win.document.createElement('iframe');iframe.style.border = 'none';iframe.style.width = '100%';iframe.style.height = '100%';iframe.style.margin = '0';iframe.src = url;win.document.body.appendChild(iframe);})();
 ```
 this script is very helpful and can bypass goguardian and hapara
### Golden Cookie Notify
```js
javascript:(function() {Game.LoadMod('https://kiraacorsac.github.io/GoldenCookieObserver/GoldenCookieObserver.js'); }());
```
this script is helpful and makes a little beep when a golden cookie pops up in cookie clicker!
### Inspect element/ xray
```js
javascript:function loadScript(scriptURL) %7B var scriptElem = document.createElement('SCRIPT'); scriptElem.setAttribute('language', 'JavaScript'); scriptElem.setAttribute('src', scriptURL); document.body.appendChild(scriptElem);%7DloadScript('http://westciv.com/xray/thexray.js');
```
this script is just inspect element (no console)
### Eval.js
```js
javascript:var s=document.createElement('script');s.type='text/javascript';s.src='https://sheeptester.github.io/javascripts/eval.js';document.body.appendChild(s);void(0);
```
its a javascript console, very useful
### Auto CLicker
```js
javascript:var DELAY = 1;var autoClickerStyleElement = document.createElement("style");autoClickerStyleElement.innerHTML="*{cursor: crosshair !important;}";document.body.appendChild(autoClickerStyleElement);function addClicker(e) {if(!e.isTrusted) {return;}if(e.target.classList.contains("auto-clicker-target")) {e.target.classList.remove("auto-clicker-target");} else {e.target.classList.add("auto-clicker-target");}document.body.removeChild(autoClickerStyleElement);document.body.removeEventListener("click", addClicker);e.preventDefault();autoClick(e.target);}function autoClick(element) {if(element.classList.contains("auto-clicker-target")) {element.click();setTimeout(function(){ autoClick(element); }, DELAY);}}document.bod
```
the name can explain itself
### Tab renamer
```js 
javascript:(function(){var title=prompt("New title?");document.title=title})();
```
allows you to rename tabs
### Script Remover
```js
 javascript:if(frames.length){alert('Sorry, doesn\'t work in frames.');}else{while((es=document.getElementsByTagName('script')).length){es[0].parentNode.removeChild(es[0]);}es=document.all;for(i=0;i<es.length;++i){e=es[i];for(p in e){if(!p.indexOf('on')&&e[p]){e[p]=null;}}}document.write(document.documentElement.outerHTML);document.close();onerror=function(){return true}}//4umi.com
 ```
 all it does is remove all active scripts you have
 ### link highlighter
 ```js
 javascript:for(nIx5Bs=0;nIx5Bs<document.all.length;nIx5Bs++){if(document.all[nIx5Bs].tagName=='A'){with(document.all[nIx5Bs].style){if(backgroundColor=='yellow'){void(backgroundColor=document.bgColor)}else{void(backgroundColor='yellow')}}}}
 ```
 useful for dodging links
### LTBEEF 3kh0 Extension remover
```js
javascript:(function () {var a = document.createElement('script');a.src = 'https://cdn.jsdelivr.net/gh/FogNetwork/Ingot/ingot.min.js';document.body.appendChild(a);}())
```
this one is very very useful!
### Ingot AntiExt
```js
javascript:(function () {var a = document.createElement('script');a.src = 'https://cdn.jsdelivr.net/gh/FogNetwork/Ingot@latest/ingot.min.js';document.body.appendChild(a);}())
```
this is 3kh0s extension remover except with a better UI
### securly
```js
javascript:(function()%7Bconst loadScript %3D async(url) %3D> %7B%0A const response %3D await fetch(url)%0A const script %3D await response.text()%0A eval(script)%0A%7D%0A%0Aconst scriptUrl %3D "https%3A%2F%2Fraw.githubusercontent.com%2Fsecurlyunblocker%2FSU1%2Fmain%2Fmain.js"%0AloadScript(scriptUrl)%7D)()%3B
```
this is called securly unbl0cker and it has proxies and other very useful tools
### Avo
```js
javascript:(function () {var a = document.createElement('script');a.src = 'https://cdn.jsdelivr.net/gh/FogNetwork/Avo/avo.min.js';document.body.appendChild(a);}())
```
this is a lightweight bookmaarklet made by FogNetwork

- [Ingot](https://fognetwork.github.io/Ingot/)  
  
 
- [LTBEEF](https://compactcow.com/ltbeef/)  
  

  
- [Swamp Launcher](https://www.youtube.com/watch?v=qo-hx0tOYxI)

- [Chaos](https://xlak.github.io/chaos/)  
  


- [Alphabetic](https://xlak.github.io/alphabetic/)  
  
  
  
- [GoGuardian close prevention](https://github.com/yeeteeyt/goguardian-bypass)  
  

  
- [Hide tabs from Hapara](https://raw.githubusercontent.com/FreshPenguin112/bookmarklets/main/hapara%20tab%20hide%20XD) ([Source on GitHub](https://github.com/ConnorCodesatSchool/HaparaDelete/issues/2))
  

 
  Join the Titanium Network Discord server for more links in case these are blocked.
  
- [3kh0 Unblocked Games](https://3kh0.github.io/)

  







## Useful Resource
[LTBEEF Github Page](https://github.com/3kh0/ext-remover) (Source code for LTBEEF. Contains a funny message for sysadmins.)  
[Ingot Github Page](https://github.com/FogNetwork/Ingot) (Source code for Ingot.)  
[TitaniumNetwork Discord](https://discord.gg/unblock) (Join to get proxy links)  
[Hapara - Preventing student loopholes](https://support.hapara.com/hc/en-us/articles/230060007-Strengthening-Highlights-and-preventing-student-loopholes) (Try these in case your school didn't implement the patches properly)  
[k12sysadmin on Reddit](https://reddit.com/r/k12sysadmin) (See what the sysadmins are talking about)  
[TN-Decompile](https://github.com/TN-Decompile) (Decompiled source code for some school spware)  

