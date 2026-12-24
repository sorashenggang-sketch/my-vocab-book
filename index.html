<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#f6f7fb">
<title>英単語カード帳</title>
<style>
:root{--bg:#f5f6fa;--card:#fff;--ink:#202436;--muted:#70778b;--line:#e4e7ef;--blue:#4169e1;--blue2:#edf1ff;--green:#18794e;--red:#c0392b}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif}
main{max-width:620px;margin:0 auto;padding:22px 16px 44px}
header{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-bottom:18px}
h1{font-size:23px;margin:0} .sub{font-size:13px;color:var(--muted);margin-top:5px}
.pill{font-size:12px;background:var(--blue2);color:var(--blue);padding:7px 10px;border-radius:99px;white-space:nowrap}
.panel,.card{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:18px;box-shadow:0 4px 18px #18254a08}
.progress{height:7px;background:#e9ebf2;border-radius:10px;overflow:hidden;margin:8px 0 16px}
.bar{height:100%;background:var(--blue);width:0%;transition:width .2s}
.meta{display:flex;justify-content:space-between;color:var(--muted);font-size:13px}
.question{font-size:14px;color:var(--muted);margin:10px 0 8px}
.word{font-size:30px;font-weight:750;line-height:1.25;margin:8px 0 18px;overflow-wrap:anywhere}
.answer-list{display:grid;gap:9px}
.answer-input{width:100%;padding:14px;border:1.5px solid var(--line);border-radius:12px;font-size:17px;background:white;color:var(--ink)}
.answer-input:focus{outline:3px solid #4169e122;border-color:var(--blue)}
button{border:0;border-radius:12px;padding:13px 15px;font-size:15px;font-weight:650;cursor:pointer}
button:disabled{opacity:.42;cursor:not-allowed}
.primary{background:var(--blue);color:white;width:100%;margin-top:14px}
.secondary{background:var(--blue2);color:var(--blue)}
.ghost{background:#f0f1f5;color:#444b5c}
.feedback{display:none;margin-top:14px;padding:13px;border-radius:12px;line-height:1.55;font-size:14px}
.feedback.good{display:block;background:#eaf7f0;color:var(--green)}
.feedback.bad{display:block;background:#fff0ee;color:var(--red)}
.feedback strong{display:block;margin-bottom:4px}
.actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:14px}
.actions button{flex:1}
.small{font-size:12px;color:var(--muted);line-height:1.5}
.section-title{font-size:17px;margin:0 0 12px}
details{margin-top:18px}
summary{cursor:pointer;font-weight:700;padding:8px 0}
label{font-size:13px;color:var(--muted);display:block;margin:10px 0 5px}
input[type=text]{width:100%;padding:12px;border:1px solid var(--line);border-radius:10px;font-size:15px}
.row{display:grid;grid-template-columns:1fr auto;gap:8px;align-items:center}
.word-list{display:grid;gap:8px;margin-top:12px}
.word-item{display:flex;justify-content:space-between;gap:10px;align-items:center;padding:10px;border:1px solid var(--line);border-radius:10px;font-size:14px}
.word-item button{padding:8px 10px;font-size:12px}
.notice{margin-top:12px;color:var(--muted);font-size:12px}
@media(max-width:380px){main{padding:16px 12px 32px}.word{font-size:27px}}
</style>
</head>
<body>
<main>
<header>
 <div><h1>英単語カード帳</h1><div class="sub">日本語を見て、英語で答えよう</div></div>
 <div class="pill" id="countPill">全22語</div>
</header>

<section class="panel">
 <div class="meta"><span id="position">1 / 22</span><span id="score">正解 0問</span></div>
 <div class="progress"><div class="bar" id="bar"></div></div>
 <div class="question">この意味に合う英語を入力</div>
 <div class="word" id="prompt">美しい</div>
 <div class="answer-list" id="answerFields"></div>
 <button class="primary" id="checkBtn">回答する</button>
 <div class="feedback" id="feedback" aria-live="polite"></div>
 <div class="actions">
  <button class="secondary" id="nextBtn" disabled>次へ</button>
  <button class="ghost" id="skipBtn">あとで</button>
 </div>
 <p class="notice">※正解を確認するまで「次へ」は押せません。答えが複数ある単語は、欄を分けて入力してね。</p>
</section>

<details class="panel">
 <summary>単語を追加する</summary>
 <label for="newJa">日本語</label><input id="newJa" type="text" placeholder="例：美しい">
 <label for="newEn">英語の答え（複数ある場合は / で区切る）</label><input id="newEn" type="text" placeholder="例：beautiful / pretty">
 <button class="primary" id="addBtn">単語を追加</button>
 <p class="small">追加した単語はこのブラウザに保存されるよ。</p>
</details>

<details class="panel">
 <summary>単語一覧・削除</summary>
 <div class="word-list" id="wordList"></div>
</details>
</main>
<script>
const starter = [
["美しい",["beautiful","pretty"]],
["楽しい",["enjoyable","entertaining"]],
["有名な",["famous","well-known"]],
["静かな",["quiet","calm","peaceful"]],
["落ち着いた",["peaceful","quiet","calm"]],
["くつろいだ",["relaxing","homey"]],
["居心地がよい",["comfortable","cozy"]],
["神聖な",["sacred","holy"]],
["壮大な",["magnificent","grand","spectacular"]],
["荘厳な",["solemn"]],
["独特の",["unique","special","original"]],
["伝統的な",["traditional"]],
["現代的な",["modern","contemporary"]],
["自然豊かな",["rich in nature"]],
["色彩豊かな",["colorful"]],
["新鮮な",["fresh"]],
["魅力的な",["attractive","fascinating","charming","appealing"]],
["息を飲むような",["breathtaking"]],
["古風な",["antique","old-fashioned"]],
["手作りの",["handmade","homemade"]],
["歴史上の",["historical"]],
["歴史的に有名な",["historic"]]
];
const STORAGE="myVocabBook_v2";
let words;
try{words=JSON.parse(localStorage.getItem(STORAGE))||starter.map(x=>({ja:x[0],answers:x[1]}));}
catch(e){words=starter.map(x=>({ja:x[0],answers:x[1]}));}
let order=words.map((_,i)=>i), index=0, correct=0, answered=false, deferred=[];
const $=id=>document.getElementById(id);
function save(){localStorage.setItem(STORAGE,JSON.stringify(words));}
function norm(s){return s.trim().toLowerCase().replace(/[’']/g,"'").replace(/\s+/g," ");}
function render(){
 if(!words.length){$("prompt").textContent="単語がありません";$("answerFields").innerHTML="";$("position").textContent="0 / 0";$("countPill").textContent="全0語";$("checkBtn").disabled=true;$("nextBtn").disabled=true;return;}
 if(index>=order.length) index=0;
 const item=words[order[index]];
 $("prompt").textContent=item.ja;
 $("position").textContent=(index+1)+" / "+order.length;
 $("score").textContent="正解 "+correct+"問";
 $("countPill").textContent="全"+words.length+"語";
 $("bar").style.width=((index)/Math.max(order.length,1)*100)+"%";
 $("answerFields").innerHTML="";
 item.answers.forEach((_,i)=>{
  const input=document.createElement("input");
  input.className="answer-input";input.type="text";input.autocomplete="off";input.autocapitalize="none";
  input.placeholder="答え "+(i+1);input.setAttribute("aria-label","答え "+(i+1));
  input.addEventListener("keydown",e=>{if(e.key==="Enter"&&!answered)check();});
  $("answerFields").appendChild(input);
 });
 $("feedback").className="feedback";$("feedback").textContent="";
 $("checkBtn").disabled=false;$("checkBtn").textContent="回答する";
 $("nextBtn").disabled=true;answered=false;
}
function check(){
 if(answered)return;
 const item=words[order[index]], fields=[...$("answerFields").querySelectorAll("input")];
 const vals=fields.map(x=>norm(x.value));
 if(vals.some(x=>!x)){ $("feedback").className="feedback bad";$("feedback").textContent="すべての回答欄に入力してね。";return;}
 const expected=item.answers.map(norm);
 const allCorrect=vals.length===expected.length && vals.every(v=>expected.includes(v)) && new Set(vals).size===expected.length;
 answered=true;
 if(allCorrect){correct++;$("feedback").className="feedback good";$("feedback").innerHTML="<strong>正解！</strong>よくできたね！";}
 else{$("feedback").className="feedback bad";$("feedback").innerHTML="<strong>不正解</strong>正しい答え："+item.answers.map(escapeHtml).join(" / ");}
 $("score").textContent="正解 "+correct+"問";
 $("checkBtn").disabled=true;$("nextBtn").disabled=false;
 fields.forEach(x=>x.disabled=true);
}
function next(){
 if(!answered)return;
 index++;
 if(index>=order.length){index=0;order=words.map((_,i)=>i);$("feedback").className="feedback good";$("feedback").textContent="このセットは終了！もう一周できるよ。";}
 render();
}
function escapeHtml(s){return s.replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));}
$("checkBtn").addEventListener("click",check);
$("nextBtn").addEventListener("click",next);
$("skipBtn").addEventListener("click",()=>{if(!words.length)return;index=(index+1)%order.length;render();});
$("addBtn").addEventListener("click",()=>{
 const ja=$("newJa").value.trim(), answers=$("newEn").value.split("/").map(x=>x.trim()).filter(Boolean);
 if(!ja||!answers.length){alert("日本語と英語の答えを入力してね。");return;}
 words.push({ja,answers});order=words.map((_,i)=>i);save();$("newJa").value="";$("newEn").value="";render();renderList();
});
function renderList(){
 $("wordList").innerHTML="";
 words.forEach((w,i)=>{
  const div=document.createElement("div");div.className="word-item";
  const span=document.createElement("span");span.textContent=w.ja+" — "+w.answers.join(" / ");
  const btn=document.createElement("button");btn.className="ghost";btn.textContent="削除";
  btn.addEventListener("click",()=>{if(!confirm("「"+w.ja+"」を削除する？"))return;words.splice(i,1);order=words.map((_,j)=>j);index=0;save();render();renderList();});
  div.append(span,btn);$("wordList").appendChild(div);
 });
}
render();renderList();
</script>
</body>
</html>
