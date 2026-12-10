# my-movie-ai-copyright-scanner

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>MY MOVIE AI COPYRIGHT SCANNER</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#101522;color:#f4f6fc;font-family:Arial,sans-serif}
header{padding:25px 18px;background:#171f31;border-bottom:1px solid #30394b}
h1{font-size:23px;margin:0 0 8px}
p{color:#aeb8ca;line-height:1.6}
main{max-width:760px;margin:auto;padding:18px}
.card{background:#1b2639;border:1px solid #344057;border-radius:16px;padding:18px;margin:16px 0}
button,.upload{border:0;border-radius:11px;padding:14px;background:#6c78ff;color:white;font-weight:bold;font-size:15px;cursor:pointer}
button:disabled{opacity:.5}
.upload{display:block;text-align:center;margin:15px 0}
input[type=file]{display:none}
video{width:100%;max-height:300px;background:#000;border-radius:10px}
label.question{display:block;margin:15px 0;color:#e1e7f1}
select{display:block;width:100%;padding:12px;margin-top:7px;background:#111b2c;color:white;border:1px solid #48546b;border-radius:9px}
.stat{display:flex;gap:10px;flex-wrap:wrap}
.stat div{background:#26344b;padding:12px;border-radius:10px;flex:1;min-width:100px}
small{color:#9eabc0}
#results{line-height:1.8;white-space:pre-wrap;overflow-wrap:anywhere}
.good{color:#7de0a2}.warn{color:#ffcf75}.bad{color:#ff8585}
footer{text-align:center;padding:25px;color:#8290a7;font-size:12px}
</style>
</head>
<body>
<header>
<h1>🎬 MY MOVIE AI</h1>
<p>COPYRIGHT SCANNER · Burmese + English</p>
</header>
<main>
<div class="card">
<h2 id="heading">Video Risk Scanner</h2>
<p id="intro">Upload your Movie Recap video for a preliminary risk review.</p>
<button onclick="toggleLang()">မြန်မာ / English</button>
<label class="upload" for="videoFile">📁 Select Video / ဗီဒီယိုရွေးပါ</label>
<input id="videoFile" type="file" accept="video/*">
<video id="video" controls hidden></video>
<p id="fileInfo">No video selected.</p>
<button id="scanBtn" disabled>🔍 Scan Video</button>
</div>

<div class="card">
<h2>Content & Permission Check</h2>
<label class="question">Do you have permission to use the movie footage?
<select id="footage">
<option value="unknown">Not sure / မသေချာ</option>
<option value="yes">Yes / ရှိသည်</option>
<option value="no">No / မရှိ</option>
</select></label>

<label class="question">Do you have permission to use the music?
<select id="music">
<option value="unknown">Not sure / မသေချာ</option>
<option value="yes">Yes / ရှိသည်</option>
<option value="no">No / မရှိ</option>
</select></label>

<label class="question">Does your video contain original commentary or analysis?
<select id="commentary">
<option value="no">No / မပါ</option>
<option value="yes">Yes / ပါသည်</option>
</select></label>

<label class="question">Is the footage mostly reused movie scenes?
<select id="reused">
<option value="yes">Yes / ဟုတ်သည်</option>
<option value="no">No / မဟုတ်ပါ</option>
<option value="unknown">Not sure / မသေချာ</option>
</select></label>
</div>

<div class="card">
<h2>📊 Scan Results / စစ်ဆေးချက်</h2>
<div class="stat">
<div>Frames<br><strong id="frameCount">0</strong></div>
<div>Dark flags<br><strong id="darkCount">0</strong></div>
<div>Repeated flags<br><strong id="repeatCount">0</strong></div>
</div>
<p id="riskLabel">Waiting for scan...</p>
<div id="results">Your report will appear here.</div>
<button id="downloadBtn" disabled>⬇ Download JSON Report</button>
</div>

<div class="card">
<h3>⚠️ Important Notice</h3>
<p>This scanner checks selected visual indicators only. It does not connect to Facebook Rights Manager or any private copyright database. It cannot confirm whether a video is copyright-free or guaranteed safe.</p>
</div>
</main>
<footer>MY MOVIE AI COPYRIGHT SCANNER · Build 0.2</footer>

<script>
const $=id=>document.getElementById(id);
let file=null, report=null, lang="en";

function toggleLang(){
lang=lang==="en"?"my":"en";
$("heading").textContent=lang==="my"?"ဗီဒီယို မူပိုင်ခွင့်အန္တရာယ် စစ်ဆေးရန်":"Video Risk Scanner";
$("intro").textContent=lang==="my"?"ဗီဒီယိုတင်ပြီး အန္တရာယ်ညွှန်ပြချက်များကို စစ်ဆေးပါ။":"Upload your Movie Recap video for a preliminary risk review.";
$("scanBtn").textContent=lang==="my"?"ဗီဒီယို စစ်ဆေးမည်":"🔍 Scan Video";
}

$("videoFile").onchange=()=>{
file=$("videoFile").files[0];
if(!file)return;
const video=$("video");
video.src=URL.createObjectURL(file);
video.hidden=false;
$("fileInfo").textContent=file.name+" · "+(file.size/1048576).toFixed(2)+" MB";
$("scanBtn").disabled=false;
$("results").textContent="Video selected. Ready to scan.";
};

function getFrame(video){
const c=document.createElement("canvas");
c.width=160;c.height=90;
const ctx=c.getContext("2d",{willReadFrequently:true});
ctx.drawImage(video,0,0,160,90);
const data=ctx.getImageData(0,0,160,90).data;
let total=0, bins=new Array(16).fill(0);
for(let i=0;i<data.length;i+=16){
const r=data[i],g=data[i+1],b=data[i+2];
const lum=(r+g+b)/3;
total+=lum;
bins[Math.min(15,Math.floor(lum/16))]++;
}
const avg=total/(data.length/16);
const norm=bins.map(x=>x/(160*90/4));
return {avg,bins:norm};
}

function similarity(a,b){
let diff=0;
for(let i=0;i<a.length;i++)diff+=Math.abs(a[i]-b[i]);
return 1-diff/2;
}

async function scan(){
if(!file)return;
const v=$("video");
$("scanBtn").disabled=true;
$("results").textContent="Scanning video frames...";
const duration=v.duration;
if(!Number.isFinite(duration)||duration<=0){
$("results").textContent="Unable to read video duration.";
$("scanBtn").disabled=false;return;
}
const total=Math.min(24,Math.max(4,Math.ceil(duration/5)));
let frames=[],dark=[],repeated=[];
try{
for(let i=0;i<total;i++){
const time=duration*(i+0.5)/total;
v.currentTime=time;
await new Promise((resolve,reject)=>{
const timer=setTimeout(()=>reject(new Error("Frame timeout")),10000);
v.addEventListener("seeked",()=>{clearTimeout(timer);resolve()},{once:true});
});
const frame=getFrame(v);
frames.push({time:Number(time.toFixed(2)),...frame});
if(frame.avg<35)dark.push(Number(time.toFixed(2)));
}
for(let i=1;i<frames.length;i++){
if(similarity(frames[i-1].bins,frames[i].bins)>0.96){
repeated.push({time1:frames[i-1].time,time2:frames[i].time});
}
}
}catch(e){
$("results").textContent="Could not scan all frames. Try another video format.";
$("scanBtn").disabled=false;return;
}
const footage=$("footage").value;
const music=$("music").value;
const commentary=$("commentary").value;
const reused=$("reused").value;
let points=0, reasons=[];
if(footage==="no"){points+=4;reasons.push("No footage permission confirmed.");}
if(footage==="unknown"){points+=2;reasons.push("Footage permission is unknown.");}
if(music==="no"){points+=3;reasons.push("No music permission confirmed.");}
if(music==="unknown"){points+=2;reasons.push("Music permission is unknown.");}
if(commentary==="no"){points+=2;reasons.push("No original commentary declared.");}
if(reused==="yes"){points+=2;reasons.push("Mostly reused movie scenes declared.");}
if(reused==="unknown"){points+=1;reasons.push("Reused footage status is unknown.");}
if(dark.length){reasons.push("Dark frames detected. This is a visual quality flag, not proof of copyright infringement.");}
if(repeated.length){reasons.push("Similar sampled frames detected. This is not a copyright match.");}
let level=points>=7?"HIGH":points>=3?"MEDIUM":"REVIEW REQUIRED";
report={
product:"MY MOVIE AI COPYRIGHT SCANNER",
version:"0.2",
file:file.name,
size_bytes:file.size,
duration_seconds:Number(duration.toFixed(2)),
sampled_frames:frames.length,
dark_frame_times:dark,
similar_frame_pairs:repeated,
questionnaire:{footage_permission:footage,music_permission:music,original_commentary:commentary,mostly_reused_scenes:reused},
risk_level:level,
risk_score:points,
findings:reasons,
limitations:"No Facebook Rights Manager access. No copyright reference database matching. Not legal advice. No SAFE or copyright-free guarantee."
};
$("frameCount").textContent=frames.length;
$("darkCount").textContent=dark.length;
$("repeatCount").textContent=repeated.length;
$("riskLabel").textContent="Risk assessment: "+level+" · "+points+" points";
$("riskLabel").className=points>=7?"bad":"warn";
$("results").textContent=reasons.length?reasons.map((x,i)=>(i+1)+". "+x).join("\n"):"No questionnaire risk indicators were selected. Copyright status is still unverified.";
$("downloadBtn").disabled=false;
$("scanBtn").disabled=false;
}

$("scanBtn").onclick=scan;
$("downloadBtn").onclick=()=>{
if(!report)return;
const blob=new Blob([JSON.stringify(report,null,2)],{type:"application/json"});
const url=URL.createObjectURL(blob);
const a=document.createElement("a");
a.href=url;a.download="my-movie-copyright-report.json";a.click();
URL.revokeObjectURL(url);
};
</script>
</body>
</html>
