# test
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Kiểm tra Bài 11 – 我们都是留学生</title>
<meta name="claude:search" content="Bài kiểm tra trực tuyến tiếng Trung Bài 11 giáo trình Hán ngữ quyển 1 (我们都是留学生). Học sinh nhập tên, làm lần lượt các câu trắc nghiệm từ vựng, chữ Hán, mẫu câu, sắp xếp câu và nghe hội thoại, rồi xem điểm và đáp án. Giao diện màu đỏ son trên nền giấy trắng, chữ Hán lớn.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;600;700&family=Noto+Serif+SC:wght@500;700&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light dark;--bg:light-dark(#fbf8f3,#17100e);--card:light-dark(#ffffff,#241a17);--ink:light-dark(#1d1512,#f3ebe4);--mute:light-dark(#6d625c,#b7aaa1);--red:light-dark(#b3261e,#ff7b6b);--redbg:light-dark(#b3261e,#7d1a14);--gold:light-dark(#c98a12,#f2b84b);--line:light-dark(#e7ddd3,#3b2e29);--ok:light-dark(#1f7a4a,#6fd39b);--okbg:light-dark(#e6f4ec,#173327);--bad:light-dark(#b3261e,#ff8a7d);--badbg:light-dark(#fbe9e7,#3a1915)}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.55 "Be Vietnam Pro",system-ui,sans-serif;overflow-x:clip}
.zh{font-family:"Noto Serif SC","Songti SC","SimSun",serif}
button{font:inherit;cursor:pointer}
button:focus-visible,input:focus-visible{outline:3px solid var(--gold);outline-offset:2px}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
</head>
<body>

<style>
header{background:var(--redbg);color:#fff;padding:28px 16px 30px;position:relative;overflow:hidden}
header .in{max-width:760px;margin:0 auto;position:relative;z-index:1}
header small{opacity:.85;font-size:14px}
header h1{margin:6px 0 4px;font-size:clamp(32px,7vw,48px);line-height:1.05;font-weight:700}
header p{margin:0;opacity:.9}
header .big{position:absolute;right:-10px;top:-18px;font-size:150px;line-height:1;opacity:.09;font-weight:700;letter-spacing:-6px;white-space:nowrap}
</style>
<header>
  <div class="big zh" aria-hidden="true">留学生</div>
  <div class="in">
    <small>Hán ngữ quyển 1 · Bài 11 · 第十一课</small>
    <h1 class="zh">我们都是留学生</h1>
    <p>Bài kiểm tra từ vựng, chữ Hán và mẫu câu</p>
  </div>
</header>

<style>
main{max-width:760px;margin:0 auto;padding:20px 16px 60px}
.card{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:22px}
label{display:block;font-weight:600;margin:14px 0 6px}
input[type=text]{width:100%;font:inherit;font-size:16px;padding:12px 14px;border-radius:10px;border:1px solid var(--line);background:var(--bg);color:var(--ink)}
.btn{display:inline-flex;align-items:center;justify-content:center;min-height:48px;padding:0 22px;border-radius:999px;border:0;background:var(--red);color:#fff;font-weight:700}
:root[data-theme=dark] .btn,.btn{color:light-dark(#fff,#1d1512)}
.btn.ghost{background:transparent;color:var(--ink);border:1px solid var(--line)}
.btn:disabled{opacity:.4;cursor:default}
.parts{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:10px;margin:18px 0}
.parts div{border:1px solid var(--line);border-radius:12px;padding:12px}
.parts b{display:block;font-size:26px;color:var(--red);line-height:1.1}
.parts span{font-size:14px;color:var(--mute)}
.err{color:var(--bad);font-size:14px;min-height:20px;margin-top:6px}
.note{font-size:14px;color:var(--mute)}
</style>
<main>
<section id="start" class="card">
  <h2 style="margin:0 0 4px;font-size:24px">Thông tin học sinh</h2>
  <p class="note" style="margin:0">Điền tên rồi bấm “Bắt đầu”. Làm xong, em bấm “Sao chép kết quả” và gửi cho thầy/cô.</p>
  <label for="nm">Họ và tên</label>
  <input type="text" id="nm" autocomplete="name">
  <label for="cl">Lớp</label>
  <input type="text" id="cl">
  <div class="parts" id="parts"></div>
  <div class="err" id="err"></div>
  <button class="btn" id="go">Bắt đầu làm bài</button>
</section>

<style>
#quiz{display:none}
.top{display:flex;align-items:center;gap:12px;margin-bottom:12px;flex-wrap:wrap}
.tag{background:var(--red);color:light-dark(#fff,#1d1512);font-size:13px;font-weight:700;padding:4px 10px;border-radius:999px}
.count{color:var(--mute);font-size:14px;margin-left:auto}
.bar{height:6px;background:var(--line);border-radius:6px;overflow:hidden;margin-bottom:16px}
.bar i{display:block;height:100%;background:var(--gold);width:0;transition:width .3s}
.q{font-size:18px;font-weight:600;margin:0 0 10px}
.hz{font-size:clamp(34px,9vw,56px);text-align:center;margin:8px 0 14px;color:var(--red);line-height:1.2}
.hz.s{font-size:clamp(22px,5.5vw,30px);color:var(--ink)}
audio{width:100%;margin:4px 0 14px}
.opts{display:grid;gap:10px}
.opt{text-align:left;min-height:52px;padding:12px 16px;border-radius:12px;border:2px solid var(--line);background:var(--bg);color:var(--ink);font-size:17px}
.opt.zhopt{font-size:24px}
.opt[aria-pressed=true]{border-color:var(--red);background:light-dark(#fdf0ee,#3a1d18)}
.tray{min-height:62px;border:2px dashed var(--line);border-radius:12px;padding:8px;display:flex;flex-wrap:wrap;gap:8px;margin-bottom:12px}
.pool{display:flex;flex-wrap:wrap;gap:8px}
.tok{min-height:46px;padding:4px 14px;border-radius:10px;border:1px solid var(--line);background:var(--card);color:var(--ink);font-size:22px}
.tray .tok{background:light-dark(#fdf0ee,#3a1d18);border-color:var(--red)}
.nav{display:flex;gap:10px;justify-content:space-between;margin-top:20px;flex-wrap:wrap}
.hint{font-size:14px;color:var(--mute);margin:-4px 0 10px}
</style>
<section id="quiz" class="card">
  <div class="top"><span class="tag" id="sec"></span><span class="count" id="cnt"></span></div>
  <div class="bar"><i id="bar"></i></div>
  <div id="qbox"></div>
  <div class="nav">
    <button class="btn ghost" id="prev">← Câu trước</button>
    <button class="btn" id="next">Câu tiếp →</button>
  </div>
</section>

<style>
#result{display:none}
.score{display:flex;gap:18px;align-items:center;flex-wrap:wrap}
.ring{width:130px;height:130px;border-radius:50%;display:grid;place-items:center;background:conic-gradient(var(--red) calc(var(--p)*1%),var(--line) 0);flex:none}
.ring div{width:104px;height:104px;border-radius:50%;background:var(--card);display:grid;place-items:center;text-align:center;line-height:1.1}
.ring b{font-size:34px}
.rows{display:grid;gap:10px;margin:18px 0}
.row{display:grid;grid-template-columns:8.5em minmax(0,1fr) 3.5em;gap:10px;align-items:center;font-size:15px}
.row .t{height:12px;background:var(--line);border-radius:6px;overflow:hidden}
.row .t i{display:block;height:100%;background:var(--gold)}
.rv{border-top:1px solid var(--line);padding:14px 0}
.rv .a{font-size:15px;margin-top:4px;padding:6px 10px;border-radius:8px}
.rv .y{background:var(--badbg);color:var(--bad)}
.rv .c{background:var(--okbg);color:var(--ok)}
.rv .e{font-size:14px;color:var(--mute);margin-top:4px}
.mark{font-weight:700}
</style>
<section id="result" class="card">
  <div class="score">
    <div class="ring" id="ring"><div><span><b id="ten"></b><br><small>/ 10 điểm</small></span></div></div>
    <div>
      <h2 style="margin:0;font-size:26px" id="who"></h2>
      <p style="margin:4px 0 0" id="raw"></p>
      <p class="note" style="margin:2px 0 0" id="when"></p>
    </div>
  </div>
  <div class="rows" id="rows"></div>
  <div style="display:flex;gap:10px;flex-wrap:wrap">
    <button class="btn" id="copy">Sao chép kết quả</button>
    <button class="btn ghost" id="again">Làm lại</button>
  </div>
  <p class="note" id="copied" style="min-height:20px"></p>
  <h3 style="margin:18px 0 0">Xem lại đáp án</h3>
  <div id="review"></div>
</section>
</main>

<script>
{
const SECS={v:"Từ vựng",h:"Chữ Hán",g:"Mẫu câu",o:"Sắp xếp câu",l:"Nghe hiểu"};
// a = correct option is always the first in "o"; options are shuffled at runtime
const BANK=[
// ---- Từ vựng
{s:"v",q:"Từ này nghĩa là gì?",z:"秘书",o:["thư ký","hiệu trưởng","giáo sư","học sinh"],e:"秘书 mìshū: thư ký."},
{s:"v",q:"Từ này nghĩa là gì?",z:"校长",o:["hiệu trưởng","thư ký","giáo sư","du học sinh"],e:"校长 xiàozhǎng: hiệu trưởng."},
{s:"v",q:"Từ này nghĩa là gì?",z:"欢迎",o:["chào mừng, hoan nghênh","giới thiệu","xin lỗi","cảm ơn"],e:"欢迎 huānyíng: chào mừng, hoan nghênh."},
{s:"v",q:"Từ này nghĩa là gì?",z:"都",o:["đều, cả","cũng","và","trước"],e:"都 dōu: đều, cả (phó từ)."},
{s:"v",q:"Từ này nghĩa là gì?",z:"没什么",o:["không có gì","không phải","xin lỗi","cảm ơn"],e:"没什么 méi shénme: không có gì (đáp lại 对不起)."},
{s:"v",q:"“Giáo sư” trong tiếng Trung là:",o:["教授","校长","秘书","学生"],e:"教授 jiàoshòu: giáo sư."},
{s:"v",q:"“Giới thiệu” trong tiếng Trung là:",o:["介绍","欢迎","留学","认识"],e:"介绍 jièshào: giới thiệu."},
{s:"v",q:"“Du học sinh” trong tiếng Trung là:",o:["留学生","学生","校长","老师"],e:"留学生 liúxuéshēng: lưu học sinh, du học sinh."},
{s:"v",q:"“Họ (bọn họ)” trong tiếng Trung là:",o:["他们","我们","你们","她"],e:"他们 tāmen: họ. 我们: chúng tôi; 你们: các bạn."},
{s:"v",q:"Chọn phiên âm đúng:",z:"教授",o:["jiàoshòu","jiāoshòu","jiàoshǒu","jiǎoshòu"],e:"教授 đọc là jiàoshòu."},
{s:"v",q:"Chọn phiên âm đúng:",z:"校长",o:["xiàozhǎng","xiàozhàng","xiǎozhǎng","xiàocháng"],e:"Trong 校长, 长 đọc là zhǎng (không phải cháng)."},
{s:"v",q:"Chọn phiên âm đúng:",z:"俩",o:["liǎ","liǎng","lià","liā"],e:"俩 liǎ = hai (người), ví dụ 他们俩."},
// ---- Chữ Hán
{s:"h",q:"Chữ nào đọc là “liú” (留学生)?",o:["留","贸","溜","榴"],e:"留 liú trong 留学生."},
{s:"h",q:"Chữ nào đọc là “shào” (介绍)?",o:["绍","招","沼","昭"],e:"绍 shào, bộ 纟 (mịch)."},
{s:"h",q:"Chữ nào đọc là “yíng” (欢迎)?",o:["迎","仰","抑","印"],e:"迎 yíng, bộ 辶 (sước)."},
{s:"h",q:"Chữ nào đọc là “wèi” (这位)?",o:["位","住","往","拉"],e:"位 wèi: lượng từ chỉ người, dùng lịch sự. 住 zhù là “ở”."},
{s:"h",q:"Chữ nào đọc là “men” (我们)?",o:["们","门","问","闷"],e:"们 men có bộ 亻 (nhân đứng) – chỉ người."},
{s:"h",q:"Chữ nào đọc là “dōu” (都)?",o:["都","者","部","郁"],e:"都 dōu = 者 + 阝."},
{s:"h",q:"Chữ nào đọc là “méi” (没什么)?",o:["没","设","投","汉"],e:"没 méi, bộ 氵 (ba chấm thủy)."},
{s:"h",q:"Chữ nào đọc là “qǐ” (对不起)?",o:["起","赶","超","趣"],e:"起 qǐ, bộ 走 (tẩu)."},
{s:"h",q:"Điền chữ còn thiếu:  欢 __  (chào mừng)",o:["迎","印","仰","近"],e:"欢迎 huānyíng."},
{s:"h",q:"Điền chữ còn thiếu:  校 __  (hiệu trưởng)",o:["长","张","帐","场"],e:"校长 xiàozhǎng. 张 là họ Trương (张东)."},
{s:"h",q:"Chữ “也” có mấy nét?",z:"也",o:["3 nét","2 nét","4 nét","5 nét"],e:"也: ㇆ 丨 乚 — 3 nét."},
{s:"h",q:"Chữ “留” có mấy nét?",z:"留",o:["10 nét","8 nét","9 nét","11 nét"],e:"留 có 10 nét."},
// ---- Mẫu câu
{s:"g",q:"Câu nào ĐÚNG?",o:["我们都是留学生。","都我们是留学生。","我们是都留学生。","我们是留学生都。"],e:"都 đứng sau chủ ngữ, trước động từ: 我们 + 都 + 是…"},
{s:"g",q:"Câu nào ĐÚNG?",o:["玛丽也是留学生。","也玛丽是留学生。","玛丽是也留学生。","玛丽是留学生也。"],e:"也 đứng trước động từ/tính từ, không đứng trước chủ ngữ. Sách ghi rõ: không nói *也玛丽是留学生。"},
{s:"g",q:"Khi dùng cả 也 và 都, thứ tự đúng là:",o:["他们也都是老师。","他们都也是老师。","也他们都是老师。","他们是也都老师。"],e:"Thứ tự: 也 + 都 + động từ (张东和田芳也都是留学生吗？)."},
{s:"g",q:"Chuyển “他是校长。” thành câu hỏi có/không:",o:["他是校长吗？","他吗是校长？","吗他是校长？","他是吗校长？"],e:"Câu hỏi có/không: thêm 吗 vào cuối câu trần thuật."},
{s:"g",q:"A: 你是中国人吗？ — B trả lời phủ định đúng là:",o:["不是，我是韩国人。","不，我不韩国人。","没是，我是韩国人。","是不，我是韩国人。"],e:"Phủ định của 是 là 不是 (đọc bú shì)."},
{s:"g",q:"Điền từ:  麦克是留学生，玛丽 __ 是留学生。",o:["也","都","和","先"],e:"也 = cũng (người thứ hai giống người thứ nhất)."},
{s:"g",q:"Điền từ:  麦克和玛丽 __ 是留学生。",o:["都","也","和","吗"],e:"都 = đều, tổng hợp cả hai người (chủ ngữ số nhiều)."},
{s:"g",q:"Điền từ:  张东 __ 田芳都是中国学生。",o:["和","也","都","位"],e:"和 = và, nối hai danh từ."},
{s:"g",q:"Điền từ:  这 __ 是王教授。",o:["位","个","们","俩"],e:"位 là lượng từ chỉ người, dùng khi giới thiệu một cách lịch sự."},
{s:"g",q:"“我先介绍一下儿” có nghĩa là:",o:["Trước tiên tôi xin giới thiệu một chút","Tôi giới thiệu rất lâu","Tôi chưa giới thiệu","Tôi cũng giới thiệu"],e:"先 = trước tiên; 一下儿 đặt sau động từ, chỉ hành động ngắn, nhẹ nhàng."},
{s:"g",q:"Người khác nói “对不起”, em đáp lại:",o:["没什么。","欢迎。","不是。","你好。"],e:"对不起 – 没什么 (Xin lỗi – Không có gì)."},
{s:"g",q:"Trong “不是”, chữ 不 đọc là:",o:["bú","bù","bǔ","bū"],e:"不 đứng trước âm tiết thanh 4 (shì) thì đổi thành thanh 2: bú shì."},
// ---- Sắp xếp câu
{s:"o",q:"Sắp xếp thành câu đúng:",t:["我们","都","是","留学生"],e:"我们都是留学生。"},
{s:"o",q:"Sắp xếp thành câu đúng:",t:["她","也","是","留学生"],e:"她也是留学生。"},
{s:"o",q:"Sắp xếp thành câu đúng:",t:["我","先","介绍","一下儿"],e:"我先介绍一下儿。"},
{s:"o",q:"Sắp xếp thành câu đúng:",t:["这","位","是","王教授"],e:"这位是王教授。"},
{s:"o",q:"Sắp xếp thành câu đúng:",t:["他们","俩","不是","留学生"],e:"他们俩不是留学生。"},
{s:"o",q:"Sắp xếp thành câu hỏi đúng:",t:["你","也","是","中国人","吗"],e:"你也是中国人吗？"},
// ---- Nghe hiểu
{s:"l",au:"11-1",q:"Nghe đoạn 1. Ai là người giới thiệu?",o:["秘书 (thư ký)","马校长 (hiệu trưởng Mã)","王教授 (giáo sư Vương)","留学生 (du học sinh)"],e:"秘书：我先介绍一下儿，这是马校长，这位是王教授。"},
{s:"l",au:"11-1",q:"Nghe đoạn 1. Ông Vương làm nghề gì?",o:["教授 – giáo sư","校长 – hiệu trưởng","秘书 – thư ký","学生 – học sinh"],e:"这位是王教授。"},
{s:"l",au:"11-1",q:"Nghe đoạn 1. Hiệu trưởng Mã nói gì với giáo sư Vương?",o:["欢迎您，王教授。","对不起，王教授。","谢谢，王教授。","你好吗，王教授？"],e:"马校长：欢迎您，王教授。 — 王教授：谢谢！"},
{s:"l",au:"11-2",q:"Nghe đoạn 2. 罗兰 (Roland) có phải du học sinh không?",o:["Có, cô ấy cũng là du học sinh","Không, cô ấy là học sinh Trung Quốc","Không, cô ấy là giáo sư","Không nói đến"],e:"她也是留学生。我们都是留学生。"},
{s:"l",au:"11-2",q:"Nghe đoạn 2. 张东 và 田芳 là ai?",o:["Đều là học sinh Trung Quốc","Đều là du học sinh","Đều là giáo sư","Một người là du học sinh, một người là học sinh"],e:"不，他们俩不是留学生。他们都是中国学生。"},
{s:"l",au:"11-3",q:"Nghe đoạn 3. 李昌浩 là người nước nào?",o:["Hàn Quốc","Trung Quốc","Nhật Bản","Mỹ"],e:"不是。我是韩国人。"},
{s:"l",au:"11-3",q:"Nghe đoạn 3. 爱德华 nói gì khi đoán nhầm?",o:["对不起。","没什么。","欢迎。","谢谢。"],e:"爱德华：对不起。 — 李昌浩：没什么。"}
];
const ORDER=["v","h","g","o","l"];
const $=id=>document.getElementById(id);
const esc=s=>String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
const shuf=a=>{a=a.slice();for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]]}return a};
const isZh=s=>/[一-鿿]/.test(s);
let Q=[],ans=[],cur=0,name="",cls="",t0=0;

$("parts").innerHTML=ORDER.map(k=>`<div><b>${BANK.filter(x=>x.s==k).length}</b><span>${SECS[k]}</span></div>`).join("");

function build(){
  Q=[];
  ORDER.forEach(k=>{
    const part=BANK.filter(x=>x.s==k);
    (k=="l"?part:shuf(part)).forEach(x=>{
      const q={...x};
      if(x.t){let t;do{t=shuf(x.t)}while(t.join("")==x.t.join(""));q.pool=t}
      else q.opts=shuf(x.o.map((v,i)=>({v,ok:i==0})));
      Q.push(q)
    })
  });
  ans=Q.map(q=>q.t?[]:null);cur=0
}

function render(){
  const q=Q[cur],a=ans[cur];
  $("sec").textContent=SECS[q.s];
  $("cnt").textContent=`Câu ${cur+1} / ${Q.length}`;
  $("bar").style.width=((cur+1)/Q.length*100)+"%";
  let h=`<p class="q">${esc(q.q)}</p>`;
  if(q.au)h+=`<audio controls preload="none" src="audio/${q.au}.mp3"></audio>`;
  if(q.z)h+=`<div class="hz zh">${esc(q.z)}</div>`;
  if(q.t){
    h+=`<p class="hint">Bấm các từ theo đúng thứ tự. Bấm lại từ ở ô trên để bỏ ra.</p><div class="tray" id="tray">${a.map((w,i)=>`<button class="tok zh" data-r="${i}">${esc(w)}</button>`).join("")}</div>`;
    const left=q.pool.slice();a.forEach(w=>left.splice(left.indexOf(w),1));
    h+=`<div class="pool">${q.pool.map((w,i)=>{const used=!left.includes(w)?1:(left.splice(left.indexOf(w),1),0);return used?"":`<button class="tok zh" data-p="${i}">${esc(w)}</button>`}).join("")}</div>`;
  }else{
    h+=`<div class="opts">${q.opts.map((o,i)=>`<button class="opt${isZh(o.v)&&o.v.length<=4?" zh zhopt":isZh(o.v)?" zh":""}" data-i="${i}" aria-pressed="${a===i}">${esc(o.v)}</button>`).join("")}</div>`
  }
  $("qbox").innerHTML=h;
  $("prev").disabled=cur==0;
  $("next").textContent=cur==Q.length-1?"Nộp bài":"Câu tiếp →";
}

$("qbox").addEventListener("click",e=>{
  const b=e.target.closest("button");if(!b)return;const q=Q[cur];
  if(b.dataset.i!=null){ans[cur]=+b.dataset.i;render()}
  else if(b.dataset.p!=null){ans[cur].push(q.pool[+b.dataset.p]);render()}
  else if(b.dataset.r!=null){ans[cur].splice(+b.dataset.r,1);render()}
});
$("prev").onclick=()=>{if(cur>0){cur--;render();window.scrollTo(0,0)}};
$("next").onclick=()=>{
  if(cur<Q.length-1){cur++;render();window.scrollTo(0,0);return}
  const miss=Q.filter((q,i)=>q.t?ans[i].length!=q.t.length:ans[i]==null).length;
  if(miss&&!$("next").dataset.warn){$("next").dataset.warn=1;$("next").textContent=`Còn ${miss} câu chưa làm – bấm lần nữa để nộp`;return}
  finish()
};

function correct(i){const q=Q[i],a=ans[i];return q.t?a.join("")==q.t.join(""):a!=null&&q.opts[a].ok}

let summary="";
function finish(){
  delete $("next").dataset.warn;
  const n=Q.filter((_,i)=>correct(i)).length,ten=Math.round(n/Q.length*100)/10;
  const mins=Math.max(1,Math.round((Date.now()-t0)/60000));
  const d=new Date(),ds=d.toLocaleString("vi-VN");
  $("ten").textContent=ten.toLocaleString("vi-VN");
  $("ring").style.setProperty("--p",n/Q.length*100);
  $("who").textContent=name+(cls?" · Lớp "+cls:"");
  $("raw").innerHTML=`Đúng <span class="mark">${n}/${Q.length}</span> câu`;
  $("when").textContent=`Nộp lúc ${ds} · làm trong khoảng ${mins} phút`;
  const per=ORDER.map(k=>{const ix=Q.map((q,i)=>q.s==k?i:-1).filter(i=>i>=0);const c=ix.filter(correct).length;return{k,c,t:ix.length}});
  $("rows").innerHTML=per.map(p=>`<div class="row"><span>${SECS[p.k]}</span><span class="t"><i style="width:${p.c/p.t*100}%"></i></span><b>${p.c}/${p.t}</b></div>`).join("");
  $("review").innerHTML=Q.map((q,i)=>{
    const ok=correct(i);
    const mine=q.t?(ans[i].join("")||"(chưa làm)"):(ans[i]==null?"(chưa làm)":q.opts[ans[i]].v);
    const right=q.t?q.t.join(""):q.opts.find(o=>o.ok).v;
    return `<div class="rv"><div><b>${i+1}.</b> ${esc(q.q)} ${q.z?`<span class="zh" style="font-size:20px">${esc(q.z)}</span>`:""}</div>
    <div class="a ${ok?"c":"y"}">${ok?"✓ ":"✗ Em chọn: "}${ok?"":esc(mine)+" — Đáp án: "}<span class="zh">${esc(right)}</span></div>
    <div class="e">${esc(q.e)}</div></div>`}).join("");
  summary=`KẾT QUẢ KIỂM TRA BÀI 11 – 我们都是留学生\nHọ tên: ${name}\nLớp: ${cls||"-"}\nĐiểm: ${ten}/10 (đúng ${n}/${Q.length} câu)\n`+per.map(p=>`- ${SECS[p.k]}: ${p.c}/${p.t}`).join("\n")+`\nThời gian: ${ds} (khoảng ${mins} phút)\nCâu sai: ${Q.map((q,i)=>correct(i)?null:i+1).filter(Boolean).join(", ")||"không có"}`;
  $("quiz").style.display="none";$("result").style.display="block";$("copied").textContent="";
  window.scrollTo(0,0)
}

$("go").onclick=()=>{
  name=$("nm").value.trim();cls=$("cl").value.trim();
  if(!name){$("err").textContent="Em hãy nhập họ và tên trước nhé.";$("nm").focus();return}
  $("err").textContent="";build();t0=Date.now();
  $("start").style.display="none";$("quiz").style.display="block";render()
};
$("again").onclick=()=>{build();t0=Date.now();$("result").style.display="none";$("quiz").style.display="block";render();window.scrollTo(0,0)};
$("copy").onclick=async()=>{
  try{await navigator.clipboard.writeText(summary);$("copied").textContent="Đã sao chép. Em dán vào Zalo/Messenger để gửi thầy cô nhé."}
  catch(e){$("copied").textContent="Không sao chép được – em chụp màn hình phần điểm để gửi thầy cô nhé."}
};
}
</script>
</body>
</html>
