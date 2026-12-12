[index.html](https://github.com/user-attachments/files/36264582/index.html)
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>순례</title>
<meta name="claude:search" content="여섯 개의 대륙과 봉인된 신들, 신에게 선택받은 여행자들을 다루는 창작 세계관 소개 페이지. 보기 전용이며 소개, 대륙, 신, 여행자, 설정 노트로 나뉜다. 별빛 밤하늘과 오래된 지도를 섞은 어두운 화면. 판타지 세계관 설정집, 월드빌딩 위키와 비슷하다.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Nanum+Myeongjo:wght@400;700;800&family=Gowun+Dodum&display=swap" rel="stylesheet">
<style>
/* 레이아웃: 밤하늘 위에 지도처럼 펼쳐지는 한 장짜리 세로 스크롤. 한 칸 폭 640~1040px */
:root{
  --ink:#0d1120;
  --ink-2:#151b31;
  --parchment:#e3d6b4;
  --star:#f0cf7a;
  --mist:#9aa3c2;
  --seal:#c0645a;
  --line:rgba(227,214,180,.22);
  --font-display:"Nanum Myeongjo","Noto Serif KR",serif;
  --font-body:"Gowun Dodum","Noto Sans KR",sans-serif;
  --gutter:clamp(28px,8vw,72px);
  color-scheme:dark;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--ink);color:var(--parchment);font-family:var(--font-body);font-size:17px;line-height:1.8;-webkit-font-smoothing:antialiased;word-break:keep-all;overflow-wrap:normal}
h1,h2,h3{font-family:var(--font-display);font-weight:800;margin:0;text-wrap:balance}
p{margin:0}
a{color:var(--star)}
a:focus-visible,button:focus-visible{outline:2px solid var(--star);outline-offset:3px}
#sky{position:fixed;inset:0;width:100%;height:100%;z-index:0;pointer-events:none}
main,header,footer{position:relative;z-index:1}
.wrap{width:min(1040px,100% - 2 * var(--gutter));margin:0 auto}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<canvas id="sky" aria-hidden="true"></canvas>

<header>
<style>
.top{display:flex;gap:20px;justify-content:space-between;align-items:center;padding:20px 0;flex-wrap:wrap}
.top b{font-family:var(--font-display);font-size:20px;letter-spacing:.3em;color:var(--star)}
.top nav{display:flex;gap:6px 22px;flex-wrap:wrap;font-size:15px}
.top nav a{color:var(--mist);text-decoration:none;padding:4px 0;border-bottom:1px solid transparent}
.top nav a:hover{color:var(--parchment);border-color:var(--line)}
.hero{display:grid;grid-template-columns:1.1fr .9fr;gap:32px;align-items:center;padding:36px 0 72px}
.hero h1{font-size:clamp(64px,13vw,128px);line-height:1;letter-spacing:.12em;color:var(--parchment);text-shadow:0 0 36px rgba(240,207,122,.28)}
.hero .tag{display:inline-block;margin-top:14px;font-size:13px;color:var(--mist);border:1px dashed var(--line);padding:2px 12px;border-radius:99px}
.hero .lead{margin-top:28px;max-width:30em;font-size:19px}
.hero .lead em{font-style:normal;color:var(--star)}
.map{width:100%;max-width:400px;justify-self:center;height:auto}
@media (max-width:760px){.hero{grid-template-columns:1fr;padding-bottom:48px}.map{max-width:320px}}
</style>
<div class="wrap">
  <div class="top">
    <b>巡禮</b>
    <nav aria-label="바로가기">
      <a href="#intro">소개</a><a href="#continents">여섯 대륙</a><a href="#gods">봉인된 신들</a><a href="#travelers">여행자들</a><a href="#notes">설정 노트</a>
    </nav>
  </div>
  <div class="hero">
    <div>
      <h1>순례</h1>
      <span class="tag">임시 제목</span>
      <p class="lead">여섯 개의 대륙, 봉인된 신들. 신에게 선택받은 여행자들이 <em>잠든 신을 깨우기 위해</em> 길을 떠난다.</p>
    </div>
    <svg class="map" viewBox="0 0 400 400" role="img" aria-label="여섯 개의 점이 고리 모양으로 놓이고 가운데에 봉인 표시가 있는 지도">
      <defs><radialGradient id="glow"><stop offset="0" stop-color="#f0cf7a" stop-opacity=".35"/><stop offset="1" stop-color="#f0cf7a" stop-opacity="0"/></radialGradient></defs>
      <circle cx="200" cy="200" r="190" fill="none" stroke="#e3d6b4" stroke-opacity=".12"/>
      <circle cx="200" cy="200" r="170" fill="none" stroke="#e3d6b4" stroke-opacity=".08" stroke-dasharray="2 6"/>
      <circle cx="200" cy="200" r="90" fill="url(#glow)"/>
      <polygon points="200,70 312.6,135 312.6,265 200,330 87.4,265 87.4,135" fill="none" stroke="#e3d6b4" stroke-opacity=".4" stroke-dasharray="5 7"/>
      <g fill="#0d1120" stroke="#f0cf7a" stroke-width="1.5">
        <circle cx="200" cy="70" r="11"/><circle cx="312.6" cy="135" r="11"/><circle cx="312.6" cy="265" r="11"/>
        <circle cx="200" cy="330" r="11"/><circle cx="87.4" cy="265" r="11"/><circle cx="87.4" cy="135" r="11"/>
      </g>
      <g fill="#f0cf7a" font-family="Nanum Myeongjo, serif" font-size="12" text-anchor="middle">
        <text x="200" y="74">一</text><text x="312.6" y="139">二</text><text x="312.6" y="269">三</text>
        <text x="200" y="334">四</text><text x="87.4" y="269">五</text><text x="87.4" y="139">六</text>
      </g>
      <circle cx="200" cy="200" r="26" fill="#0d1120" stroke="#c0645a" stroke-width="1.5"/>
      <path d="M188 200h24M200 188v24" stroke="#c0645a" stroke-width="1.5" stroke-linecap="round" transform="rotate(45 200 200)"/>
    </svg>
  </div>
</div>
</header>

<main>

<section id="intro">
<style>
.sec{padding:64px 0;border-top:1px solid var(--line)}
.sec h2{font-size:clamp(28px,5vw,40px);letter-spacing:.06em}
.sec .sub{margin-top:8px;color:var(--mist);font-size:15px}
.sec .body{margin-top:28px;max-width:34em}
.sec .body p+p{margin-top:1em}
.key{color:var(--star)}
</style>
<div class="wrap sec">
  <h2>소개</h2>
  <p class="sub">이 세계가 어떤 곳인지</p>
  <div class="body">
    <p>세계에는 <span class="key">여섯 개의 대륙</span>이 있다. 그리고 신들이 있다.</p>
    <p>다만 신들은 모종의 이유로 <span class="key">봉인</span>당했다. 신에게 선택받은 여행자들은 그 봉인을 풀기 위해, 대륙에서 대륙으로 길을 옮겨 간다.</p>
    <p>이야기의 주인공은 그 여행자들이다.</p>
  </div>
</div>
</section>

<section id="continents">
<style>
.grid6{margin-top:32px;display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
.cont{background:linear-gradient(180deg,var(--ink-2),rgba(21,27,49,.55));border:1px solid var(--line);border-radius:6px;padding:22px 20px;min-height:170px;display:flex;flex-direction:column;gap:10px}
.cont .num{font-family:var(--font-display);font-size:30px;color:var(--star);line-height:1}
.cont h3{font-size:19px}
.cont p{font-size:15px;color:var(--mist);line-height:1.65}
.empty{border-style:dashed}
@media (max-width:860px){.grid6{grid-template-columns:repeat(2,1fr)}}
@media (max-width:520px){.grid6{grid-template-columns:1fr}.cont{min-height:0}}
</style>
<div class="wrap sec">
  <h2>여섯 대륙</h2>
  <p class="sub">대륙마다 이름과 풍경, 사는 이들이 채워질 자리예요</p>
  <div class="grid6">
    <article class="cont empty"><span class="num">一</span><h3>첫째 대륙</h3><p>이름 미정</p></article>
    <article class="cont empty"><span class="num">二</span><h3>둘째 대륙</h3><p>이름 미정</p></article>
    <article class="cont empty"><span class="num">三</span><h3>셋째 대륙</h3><p>이름 미정</p></article>
    <article class="cont empty"><span class="num">四</span><h3>넷째 대륙</h3><p>이름 미정</p></article>
    <article class="cont empty"><span class="num">五</span><h3>다섯째 대륙</h3><p>이름 미정</p></article>
    <article class="cont empty"><span class="num">六</span><h3>여섯째 대륙</h3><p>이름 미정</p></article>
  </div>
</div>
</section>

<section id="gods">
<style>
.seal-row{margin-top:28px;display:flex;gap:28px;align-items:center;flex-wrap:wrap}
.seal-row svg{flex:0 0 auto}
.seal-row p{flex:1 1 280px;max-width:30em}
</style>
<div class="wrap sec">
  <h2>봉인된 신들</h2>
  <p class="sub">잠든 이들</p>
  <div class="seal-row">
    <svg width="96" height="96" viewBox="0 0 96 96" aria-hidden="true">
      <circle cx="48" cy="48" r="40" fill="none" stroke="#c0645a" stroke-opacity=".5" stroke-dasharray="3 5"/>
      <circle cx="48" cy="48" r="26" fill="#151b31" stroke="#c0645a" stroke-width="1.5"/>
      <path d="M36 48h24M48 36v24" stroke="#c0645a" stroke-width="1.5" stroke-linecap="round" transform="rotate(45 48 48)"/>
    </svg>
    <p>신들은 존재한다. 하지만 모종의 이유로 봉인되어 있다. 어떤 신들이 있는지, 왜 봉인되었는지는 앞으로 이곳에 적힐 이야기예요.</p>
  </div>
</div>
</section>

<section id="travelers">
<style>
.trav{margin-top:32px;display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
.pc{border:1px dashed var(--line);border-radius:6px;padding:22px 20px;display:flex;gap:16px;align-items:center}
.pc i{flex:0 0 46px;height:46px;border-radius:50%;border:1px solid var(--star);display:grid;place-items:center;color:var(--star);font-style:normal;font-family:var(--font-display);font-size:20px}
.pc b{display:block;font-family:var(--font-display);font-size:17px}
.pc span{font-size:14px;color:var(--mist)}
@media (max-width:760px){.trav{grid-template-columns:1fr}}
</style>
<div class="wrap sec">
  <h2>여행자들</h2>
  <p class="sub">신에게 선택받은 이들</p>
  <div class="body">
    <p>여행자들은 신에게 선택받았고, 봉인을 풀기 위해 대륙을 옮겨 다닌다. 이 이야기의 주인공이다.</p>
  </div>
  <div class="trav">
    <div class="pc"><i>?</i><div><b>이름 미정</b><span>여행자 한 사람이 들어올 자리</span></div></div>
    <div class="pc"><i>?</i><div><b>이름 미정</b><span>여행자 한 사람이 들어올 자리</span></div></div>
    <div class="pc"><i>?</i><div><b>이름 미정</b><span>여행자 한 사람이 들어올 자리</span></div></div>
  </div>
</div>
</section>

<section id="notes">
<style>
.two{margin-top:32px;display:grid;grid-template-columns:1fr 1fr;gap:20px}
.box{border:1px solid var(--line);border-radius:6px;padding:24px 22px;background:rgba(21,27,49,.5)}
.box h3{font-size:18px;margin-bottom:12px;color:var(--star)}
.box ul{margin:0;padding:0;list-style:none;display:flex;flex-direction:column;gap:8px;font-size:16px}
.box li{padding-left:18px;position:relative;line-height:1.6}
.box li::before{content:"";position:absolute;left:0;top:.7em;width:7px;height:7px;border-radius:50%}
.done li::before{background:var(--star)}
.todo li::before{border:1px solid var(--mist)}
.todo li{color:var(--mist)}
@media (max-width:760px){.two{grid-template-columns:1fr}}
</style>
<div class="wrap sec">
  <h2>설정 노트</h2>
  <p class="sub">지금까지 정해진 것과 아직 비어 있는 것</p>
  <div class="two">
    <div class="box done">
      <h3>정해진 것</h3>
      <ul>
        <li>대륙은 여섯 개예요</li>
        <li>신들이 존재해요</li>
        <li>신들은 모종의 이유로 봉인당했어요</li>
        <li>신에게 선택받은 여행자들이 봉인을 풀기 위해 대륙을 이동해요</li>
        <li>여행자들이 주인공이에요</li>
        <li>제목 순례는 임시예요</li>
      </ul>
    </div>
    <div class="box todo">
      <h3>아직 정해지지 않은 것</h3>
      <ul>
        <li>세계의 정식 이름</li>
        <li>여섯 대륙의 이름과 풍경</li>
        <li>신들의 수와 이름</li>
        <li>봉인된 이유</li>
        <li>여행자들의 수와 이야기</li>
      </ul>
    </div>
  </div>
</div>
</section>

</main>

<footer>
<style>
.foot{border-top:1px solid var(--line);padding:36px 0 56px;text-align:center;color:var(--mist);font-size:14px}
</style>
<div class="wrap foot">이 페이지는 세계관이 채워지는 대로 계속 바뀌어요.</div>
</footer>

<script>
(function(){
  var c=document.getElementById('sky'),x=c.getContext('2d'),stars=[],w=0,h=0;
  var still=window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  function size(){
    var d=window.devicePixelRatio||1;
    w=window.innerWidth;h=window.innerHeight;
    c.width=w*d;c.height=h*d;x.setTransform(d,0,0,d,0,0);
    stars=[];var n=Math.round(w*h/9000);
    for(var i=0;i<n;i++)stars.push({x:Math.random()*w,y:Math.random()*h,r:Math.random()*1.2+.3,p:Math.random()*6.28,s:Math.random()*.8+.3});
    draw(0);
  }
  function draw(t){
    x.clearRect(0,0,w,h);
    for(var i=0;i<stars.length;i++){
      var s=stars[i],a=.35+.4*(still?.5:(Math.sin(t/1000*s.s+s.p)+1)/2);
      x.fillStyle='rgba(240,225,180,'+a.toFixed(3)+')';
      x.beginPath();x.arc(s.x,s.y,s.r,0,6.283);x.fill();
    }
    if(!still)requestAnimationFrame(draw);
  }
  window.addEventListener('resize',size);
  size();
})();
</script>
</body>
</html>
