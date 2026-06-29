[index.html](https://github.com/user-attachments/files/29453105/index.html)
[files.zip](https://github.com/user-attachments/files/29453104/files.zip)

<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ヘアメ室 消耗品ストック</title>
<link rel="manifest" href="./manifest.json">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<meta name="apple-mobile-web-app-title" content="消耗品ストック">
<meta name="theme-color" content="#256B43">
<link rel="apple-touch-icon" href="./icon-192.png">
<style>
:root {
  --bg: #F5F4F0;
  --surface: #FFFFFF;
  --border: #E3E1D9;
  --border-strong: #C4C2B8;
  --text: #1C1B18;
  --muted: #6A6860;
  --hint: #9C9A92;
  --green: #256B43;
  --amber: #A85E07;
  --red: #A01E1E;
  --r: 10px;
  --rs: 6px;
}
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:-apple-system,'Hiragino Kaku Gothic ProN','Yu Gothic UI',sans-serif;background:var(--bg);color:var(--text);font-size:15px;line-height:1.5;min-height:100vh}

header{background:var(--surface);border-bottom:1px solid var(--border);height:54px;display:flex;align-items:center;justify-content:space-between;padding:0 20px;position:sticky;top:0;z-index:20}
.logo{font-size:15px;font-weight:600;letter-spacing:-.02em;display:flex;align-items:center;gap:8px}
.pip{width:7px;height:7px;border-radius:50%;background:var(--green)}

main{max-width:800px;margin:0 auto;padding:24px 20px}

.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin-bottom:20px}
.stat{background:var(--surface);border:1px solid var(--border);border-radius:var(--r);padding:13px 15px}
.stat-lbl{font-size:11px;color:var(--muted);margin-bottom:4px}
.stat-num{font-size:24px;font-weight:600;letter-spacing:-.03em}
.stat-num.red{color:var(--red)}
.stat-num.amber{color:var(--amber)}
.stat-num.green{color:var(--green)}

.bar{display:flex;align-items:center;gap:6px;margin-bottom:12px;flex-wrap:wrap}
.chip{padding:5px 13px;border-radius:100px;border:1px solid var(--border);font-size:12px;font-weight:500;cursor:pointer;background:var(--surface);color:var(--muted);font-family:inherit;transition:all .12s}
.chip.on{background:var(--text);color:#fff;border-color:var(--text)}
.spacer{flex:1}
.sort-sel{padding:5px 10px;border:1px solid var(--border);border-radius:var(--rs);font-size:12px;background:var(--surface);color:var(--muted);font-family:inherit;outline:none;cursor:pointer}

.list{display:flex;flex-direction:column;gap:8px}

/* Card */
.card{background:var(--surface);border:1px solid var(--border);border-radius:var(--r);overflow:hidden;transition:border-color .12s}
.card:hover{border-color:var(--border-strong)}
.card.red{border-left:3px solid var(--red)}
.card.amber{border-left:3px solid #D97706}
.card.green{border-left:3px solid var(--green)}
.card-main{padding:13px 15px;display:flex;align-items:center;gap:12px}

/* 商品画像 */
.item-img{width:52px;height:52px;border-radius:var(--rs);object-fit:cover;flex-shrink:0;background:var(--bg);border:1px solid var(--border)}
.item-ico{width:52px;height:52px;border-radius:var(--rs);background:var(--bg);display:flex;align-items:center;justify-content:center;font-size:22px;flex-shrink:0;border:1px solid var(--border)}

.body{flex:1;min-width:0}
.iname{font-size:14px;font-weight:500;display:flex;align-items:center;gap:6px;flex-wrap:wrap}
.cycle-tag{font-size:10px;padding:1px 6px;border-radius:100px}
.cycle-tag.auto{background:#E8F5EE;color:#1a5231}
.cycle-tag.manual{background:#EEE8F8;color:#4a3b8a}
.cycle-tag.default{background:#F0F0EE;color:#6A6860}

.meta-row{display:flex;align-items:center;gap:8px;margin-top:3px;flex-wrap:wrap}
.meta{font-size:11px;color:var(--muted)}

.stock-meter{display:flex;align-items:center;gap:8px;margin-top:6px}
.stock-dots{display:flex;gap:3px;align-items:center}
.dot{width:10px;height:10px;border-radius:50%;border:1.5px solid var(--border-strong);background:var(--bg)}
.dot.filled.safe{background:var(--green);border-color:var(--green)}
.dot.filled.warn{background:#D97706;border-color:#D97706}
.dot.filled.danger{background:var(--red);border-color:var(--red)}
.stock-label{font-size:11px;color:var(--muted)}
.stock-label.danger{color:var(--red);font-weight:500}
.stock-label.warn{color:var(--amber);font-weight:500}

.price-info{font-size:11px;color:var(--muted);margin-top:2px}
.discount{color:var(--green);font-weight:500}
.next-date{font-size:11px;color:var(--hint);margin-top:2px}

.prog{height:3px;background:var(--border);border-radius:3px;margin-top:8px;overflow:hidden}
.prog-fill{height:100%;border-radius:3px;transition:width .4s}

.days-col{text-align:right;flex-shrink:0;min-width:54px}
.dnum{font-size:20px;font-weight:600;letter-spacing:-.02em;line-height:1}
.dnum.red{color:var(--red)}
.dnum.amber{color:var(--amber)}
.dnum.green{color:var(--green)}
.dsub{font-size:10px;color:var(--hint);margin-top:1px}

.actions{display:flex;flex-direction:column;gap:5px;align-items:flex-end;flex-shrink:0}
.amz{display:inline-flex;align-items:center;gap:4px;padding:6px 11px;border-radius:var(--rs);border:1px solid var(--border-strong);font-size:12px;font-weight:500;color:var(--text);background:var(--surface);cursor:pointer;text-decoration:none;font-family:inherit;transition:all .12s;white-space:nowrap}
.amz:hover{background:#FF9900;color:#fff;border-color:#FF9900}
.cycle-badge{font-size:11px;padding:4px 9px;border-radius:100px;border:1px solid var(--border);color:var(--muted);background:var(--bg);cursor:pointer;font-family:inherit;transition:all .12s}
.cycle-badge:hover{border-color:var(--green);color:var(--green)}

.cycle-drawer{display:none;padding:10px 15px 13px;border-top:1px solid var(--border);background:var(--bg)}
.cycle-drawer.open{display:block}
.drawer-row{display:flex;align-items:center;gap:8px;flex-wrap:wrap}
.drawer-hint{font-size:11px;color:var(--hint);margin-top:5px;line-height:1.5}
.cycle-in{width:72px;padding:5px 9px;border:1px solid var(--border-strong);border-radius:var(--rs);font-size:13px;font-family:inherit;background:var(--surface);color:var(--text);outline:none}
.cycle-in:focus{border-color:var(--green)}

.btn{display:inline-flex;align-items:center;gap:4px;padding:6px 12px;border:1px solid var(--border-strong);border-radius:var(--rs);font-size:12px;font-weight:500;cursor:pointer;font-family:inherit;background:var(--surface);color:var(--text);transition:background .12s}
.btn:hover{background:var(--border)}
.btn-green{background:var(--green);color:#fff;border-color:var(--green)}
.btn-green:hover{background:#1c5434}
.btn-ghost{background:transparent;border-color:transparent;color:var(--muted)}
.btn-ghost:hover{background:var(--border);color:var(--text)}
.btn-hdr{padding:7px 13px;font-size:13px}

.state{background:var(--surface);border:1px solid var(--border);border-radius:var(--r);padding:44px 20px;text-align:center;color:var(--muted)}
.state-ico{font-size:32px;margin-bottom:10px}
.state-ttl{font-size:15px;font-weight:500;color:var(--text);margin-bottom:6px}
.state-desc{font-size:13px;line-height:1.7}

/* 列構成ガイド */
.guide{background:var(--surface);border:1px solid var(--border);border-radius:var(--r);padding:14px 16px;margin-bottom:20px;font-size:12px;color:var(--muted);line-height:1.8}
.guide strong{color:var(--text)}
.guide-cols{display:flex;flex-wrap:wrap;gap:6px;margin-top:8px}
.guide-col{padding:3px 8px;border-radius:100px;background:var(--bg);border:1px solid var(--border);font-size:11px}
.guide-col.new{border-color:var(--green);color:var(--green)}

.toast{position:fixed;bottom:22px;left:50%;transform:translateX(-50%) translateY(16px);background:var(--text);color:#fff;padding:9px 18px;border-radius:100px;font-size:13px;font-weight:500;opacity:0;pointer-events:none;z-index:99;transition:all .2s}
.toast.on{opacity:1;transform:translateX(-50%) translateY(0)}

@media(max-width:540px){
  .stats{grid-template-columns:repeat(2,1fr)}
  .card-main{gap:8px}
  .days-col{min-width:44px}
  .dnum{font-size:17px}
  .actions{flex-direction:row;flex-wrap:wrap;justify-content:flex-end}
  .item-img,.item-ico{width:44px;height:44px}
}
</style>
</head>
<body>

<header>
  <div class="logo"><div class="pip"></div>ヘアメ室 消耗品</div>
  <div style="display:flex;gap:6px">
    <button class="btn btn-hdr" onclick="doRefresh()">↻ 更新</button>
  </div>
</header>

<main>
  <div id="loading" class="state">
    <div class="state-ico">⏳</div>
    <div class="state-ttl">データを読み込み中…</div>
  </div>
  <div id="err-box" class="state" style="display:none">
    <div class="state-ico">⚠️</div>
    <div class="state-ttl">読み込み失敗</div>
    <div class="state-desc" id="err-desc"></div>
    <button class="btn btn-green" style="margin-top:16px;padding:8px 16px;font-size:13px" onclick="doRefresh()">↻ 再試行</button>
  </div>
  <div id="content" style="display:none">
    <div class="stats" id="stats-row"></div>

    <!-- 列構成ガイド -->
    <div class="guide">
      <strong>スプレッドシートの列構成</strong>
      <div class="guide-cols">
        <span class="guide-col">A: 商品名</span>
        <span class="guide-col">B: AmazonURL</span>
        <span class="guide-col">C: 定価</span>
        <span class="guide-col">D: 購入価格</span>
        <span class="guide-col">E: 購入日①</span>
        <span class="guide-col">F: 個数①</span>
        <span class="guide-col">G: 購入日②</span>
        <span class="guide-col">H: 個数②</span>
        <span class="guide-col">I: 残量（個）</span>
        <span class="guide-col">J: 購入トリガー（個）</span>
        <span class="guide-col new">K: 画像URL ★新しく追加</span>
      </div>
    </div>

    <div class="bar">
      <button class="chip on" onclick="setF('all',this)">すべて</button>
      <button class="chip" onclick="setF('red',this)">要購入</button>
      <button class="chip" onclick="setF('amber',this)">もうすぐ</button>
      <button class="chip" onclick="setF('green',this)">余裕あり</button>
      <div class="spacer"></div>
      <select class="sort-sel" onchange="setSort(this.value)">
        <option value="status">ステータス順</option>
        <option value="stock">残量順</option>
        <option value="days">残り日数順</option>
        <option value="name">名前順</option>
        <option value="price">価格順</option>
      </select>
    </div>
    <div class="list" id="list"></div>
  </div>
</main>
<div class="toast" id="toast"></div>

<script>
const GAS_URL = 'https://script.google.com/macros/s/AKfycbzKsg_8wXnTyDMBtmq7znSWnBxexmx2JM8L0nGJi0iKel10NaBrRV47vLvhgNYTfa3A/exec';
const DEFAULT_CYCLE = 60;
const MAX_DOTS = 10;

// 列定義
// A=0 商品名, B=1 AmazonURL, C=2 定価, D=3 購入価格
// E=4 購入日①, F=5 個数①, G=6 購入日②, H=7 個数②
// I=8 残量（個）, J=9 購入トリガー（個）, K=10 画像URL

let items = [];
let manualCycles = JSON.parse(localStorage.getItem('hm_manual_cycles') || '{}');
let filter = 'all';
let sortBy = 'status';
let lastRows = [];

const EMOJI = {
  'コットン':'🌸','綿棒':'🪥','ティッシュ':'🧻','ウェット':'🤧',
  'アメピン':'📌','スモールピン':'📌','オニピン':'📍','ネジピン':'🔩',
  'トリエ':'💇','ビオデルマ':'💧','ウォンジョンヨ':'🎭','ブラシ':'🖌️',
  'ピン':'📌','スプレー':'💆','ワックス':'✨','オイル':'💧','パック':'🎭',
  'シャンプー':'🧴','リップ':'💄','マスク':'😷','ゴム':'🌸',
};
function guessEmoji(n){for(const[k,v]of Object.entries(EMOJI))if(n.includes(k))return v;return'📦';}

function parseDate(s){
  if(!s||!String(s).trim())return null;
  s=String(s).trim();
  let m;
  if((m=s.match(/^(\d{4})[\/\-](\d{1,2})[\/\-](\d{1,2})/)))return new Date(+m[1],+m[2]-1,+m[3]);
  if((m=s.match(/^(\d{1,2})[\/\-](\d{1,2})[\/\-](\d{4})/)))return new Date(+m[3],+m[1]-1,+m[2]);
  const d=new Date(s);return isNaN(d.getTime())?null:d;
}
function parseNum(s){
  if(s===null||s===undefined||s==='')return null;
  const n=parseFloat(String(s).replace(/[,¥￥\s個]/g,''));
  return isNaN(n)?null:n;
}
function daysBetween(a,b){return Math.round(Math.abs(b.getTime()-a.getTime())/86400000);}

function buildItems(rows){
  items=[];
  for(let i=1;i<rows.length;i++){
    const r=rows[i];
    const name=String(r[0]||'').trim();
    if(!name)continue;

    const amazonUrl  = String(r[1]||'').trim();
    const listPrice  = parseNum(r[2]);
    const buyPrice   = parseNum(r[3]);
    const d1         = parseDate(r[4]);
    const qty1       = parseNum(r[5]);
    const d2         = parseDate(r[6]);
    const qty2       = parseNum(r[7]);
    const stockQty   = parseNum(r[8]);
    const triggerQty = parseNum(r[9]);
    const imageUrl   = String(r[10]||'').trim(); // K: 画像URL

    // サイクル計算
    let cycle, cycleSource;
    if(manualCycles[name]){
      cycle=manualCycles[name]; cycleSource='manual';
    } else if(d1&&d2){
      const diff=daysBetween(d1,d2);
      const perUnit=(qty1&&qty1>1)?Math.round(diff/qty1):diff;
      cycle=Math.round(perUnit*(qty2||1));
      cycleSource='auto';
    } else {
      cycle=DEFAULT_CYCLE; cycleSource='default';
    }

    const latestDate=(!d1&&!d2)?null:!d2?d1:!d1?d2:d2>d1?d2:d1;
    const latestQty =(!d1&&!d2)?null:!d2?qty1:!d1?qty2:d2>d1?qty2:qty1;
    const daysSince=latestDate?Math.floor((Date.now()-latestDate)/86400000):null;
    const daysLeft =daysSince!==null?Math.max(0,cycle-daysSince):null;
    const nextBuyDate=latestDate?new Date(latestDate.getTime()+cycle*86400000):null;
    const discount=(listPrice&&buyPrice&&listPrice>buyPrice)?Math.round((1-buyPrice/listPrice)*100):null;

    items.push({name,amazonUrl,listPrice,buyPrice,discount,d1,d2,qty1,qty2,latestDate,latestQty,stockQty,triggerQty,imageUrl,cycle,cycleSource,daysSince,daysLeft,nextBuyDate,emoji:guessEmoji(name)});
  }
}

function status(it){
  if(it.stockQty!==null&&it.triggerQty!==null){
    if(it.stockQty<=it.triggerQty) return 'red';
    if(it.stockQty<=it.triggerQty*1.5) return 'amber';
    return 'green';
  }
  if(it.daysLeft===null) return 'green';
  if(it.daysLeft<=7) return 'red';
  if(it.daysLeft<=Math.ceil(it.cycle*0.3)) return 'amber';
  return 'green';
}
function statusOrder(s){return s==='red'?0:s==='amber'?1:2;}

function render(){
  let list=[...items].filter(it=>filter==='all'||status(it)===filter);
  list.sort((a,b)=>{
    if(sortBy==='status') return statusOrder(status(a))-statusOrder(status(b));
    if(sortBy==='stock') return (a.stockQty??9999)-(b.stockQty??9999);
    if(sortBy==='days') return (a.daysLeft??9999)-(b.daysLeft??9999);
    if(sortBy==='name') return a.name.localeCompare(b.name,'ja');
    if(sortBy==='price') return (b.buyPrice??b.listPrice??0)-(a.buyPrice??a.listPrice??0);
    return 0;
  });

  let red=0,amb=0,grn=0;
  items.forEach(it=>{const s=status(it);if(s==='red')red++;else if(s==='amber')amb++;else grn++;});
  document.getElementById('stats-row').innerHTML=`
    <div class="stat"><div class="stat-lbl">管理アイテム</div><div class="stat-num">${items.length}</div></div>
    <div class="stat"><div class="stat-lbl">要購入</div><div class="stat-num red">${red}</div></div>
    <div class="stat"><div class="stat-lbl">もうすぐ</div><div class="stat-num amber">${amb}</div></div>
    <div class="stat"><div class="stat-lbl">余裕あり</div><div class="stat-num green">${grn}</div></div>
  `;

  if(!list.length){
    document.getElementById('list').innerHTML=`<div class="state"><div class="state-ico">✅</div><div class="state-ttl">該当なし</div></div>`;
    return;
  }

  document.getElementById('list').innerHTML=list.map(it=>{
    const st=status(it);
    const fillColor=st==='red'?'#A01E1E':st==='amber'?'#D97706':'#256B43';
    const pct=it.daysLeft===null?50:Math.min(100,Math.round(it.daysLeft/it.cycle*100));
    const dLabel=it.daysLeft===null?'—':it.daysLeft===0?'今すぐ':`${it.daysLeft}日`;
    const dSub=it.daysLeft!==null&&it.daysLeft>0?'後に購入':'';

    // 画像 or 絵文字
    const imgHtml=it.imageUrl
      ? `<img class="item-img" src="${esc(it.imageUrl)}" alt="${esc(it.name)}" onerror="this.style.display='none';this.nextElementSibling.style.display='flex'">`+
        `<div class="item-ico" style="display:none">${it.emoji}</div>`
      : `<div class="item-ico">${it.emoji}</div>`;

    const dateStr=it.latestDate
      ?it.latestDate.toLocaleDateString('ja-JP',{month:'short',day:'numeric'})+'購入'
      :'購入日未登録';
    const nextStr=it.nextBuyDate
      ?'次回目安 '+it.nextBuyDate.toLocaleDateString('ja-JP',{month:'short',day:'numeric'})
      :'';

    // 在庫ドット
    let stockHtml='';
    if(it.stockQty!==null){
      const trigger=it.triggerQty||0;
      const total=Math.max(it.stockQty,trigger,5);
      const dots=Math.min(total,MAX_DOTS);
      const scale=total>MAX_DOTS?MAX_DOTS/total:1;
      const filledDots=Math.round(it.stockQty*scale);
      const triggerDots=Math.round(trigger*scale);
      let dotsHtml='';
      for(let d=1;d<=dots;d++){
        const filled=d<=filledDots;
        let cls='dot';
        if(filled){cls+=' filled';cls+=filledDots<=triggerDots?' danger':filledDots<=triggerDots*1.5?' warn':' safe';}
        dotsHtml+=`<div class="${cls}" ${d===triggerDots?'style="border-color:#A01E1E;border-width:2px"':''}></div>`;
      }
      const lCls=st==='red'?'danger':st==='amber'?'warn':'';
      const tStr=it.triggerQty!==null?` (購入トリガー: ${it.triggerQty}個)`:'';
      stockHtml=`<div class="stock-meter"><div class="stock-dots">${dotsHtml}</div><span class="stock-label ${lCls}">${it.stockQty}個${tStr}</span></div>`;
    }

    let priceStr='';
    if(it.buyPrice&&it.listPrice&&it.discount) priceStr=`¥${it.buyPrice.toLocaleString()} <span class="discount">▼${it.discount}%OFF</span> <span style="text-decoration:line-through;color:var(--hint)">¥${it.listPrice.toLocaleString()}</span>`;
    else if(it.buyPrice) priceStr=`¥${it.buyPrice.toLocaleString()}`;
    else if(it.listPrice) priceStr=`定価 ¥${it.listPrice.toLocaleString()}`;

    const tagLabel=it.cycleSource==='auto'?`自動 ${it.cycle}日`:it.cycleSource==='manual'?`手動 ${it.cycle}日`:`仮 ${it.cycle}日`;
    const tagCls=it.cycleSource==='auto'?'auto':it.cycleSource==='manual'?'manual':'default';
    const amzBtn=it.amazonUrl
      ?`<a class="amz" href="${esc(it.amazonUrl)}" target="_blank">🛒 Amazon</a>`
      :`<a class="amz" href="https://www.amazon.co.jp/s?k=${encodeURIComponent(it.name)}" target="_blank">🔍 検索</a>`;

    const cid=cEscId(it.name);
    const hint=it.cycleSource==='auto'?`購入日①②の差から自動計算（${it.cycle}日）`:it.cycleSource==='manual'?`手動設定中（${it.cycle}日）`:`購入履歴1回のみ — デフォルト${DEFAULT_CYCLE}日`;
    const resetBtn=it.cycleSource==='manual'?`<button class="btn btn-ghost" onclick="resetCycle('${cEscN(it.name)}')">自動に戻す</button>`:'';

    return `
    <div class="card ${st}">
      <div class="card-main">
        ${imgHtml}
        <div class="body">
          <div class="iname">
            ${esc(it.name)}
            <span class="cycle-tag ${tagCls}">${tagLabel}</span>
          </div>
          <div class="meta-row">
            <span class="meta">${dateStr}</span>
            ${it.latestQty?`<span class="meta">${it.latestQty}個購入</span>`:''}
          </div>
          ${stockHtml}
          ${priceStr?`<div class="price-info">${priceStr}</div>`:''}
          ${nextStr?`<div class="next-date">${nextStr}</div>`:''}
          ${it.stockQty===null?`<div class="prog"><div class="prog-fill" style="width:${pct}%;background:${fillColor}"></div></div>`:''}
        </div>
        <div class="days-col">
          <div class="dnum ${st}">${dLabel}</div>
          <div class="dsub">${dSub}</div>
        </div>
        <div class="actions">
          ${amzBtn}
          <button class="cycle-badge" onclick="toggleCE('${cid}')">⟳ サイクル</button>
        </div>
      </div>
      <div class="cycle-drawer" id="ce-${cid}">
        <div class="drawer-row">
          <input class="cycle-in" type="number" min="1" max="365" value="${it.cycle}" id="ci-${cid}">
          <span style="font-size:12px;color:var(--muted)">日</span>
          <button class="btn btn-green" onclick="saveCycle('${cEscN(it.name)}')">保存</button>
          <button class="btn" onclick="toggleCE('${cid}')">閉じる</button>
          ${resetBtn}
        </div>
        <div class="drawer-hint">${hint}</div>
      </div>
    </div>`;
  }).join('');
}

async function doRefresh(){
  document.getElementById('loading').style.display='block';
  document.getElementById('err-box').style.display='none';
  document.getElementById('content').style.display='none';
  try{
    const res=await fetch(GAS_URL);
    if(!res.ok) throw new Error(`HTTP ${res.status}`);
    const rows=await res.json();
    if(!Array.isArray(rows)||rows.length<2) throw new Error('データが空です');
    lastRows=rows;
    buildItems(rows);
    document.getElementById('loading').style.display='none';
    document.getElementById('content').style.display='';
    render();
  }catch(e){
    document.getElementById('loading').style.display='none';
    document.getElementById('err-box').style.display='block';
    document.getElementById('err-desc').innerHTML=
      'GASの設定（アクセス：全員）を確認してください。<br>'+
      `<small style="color:var(--hint)">${e.message}</small>`;
  }
}

function setF(f,el){filter=f;document.querySelectorAll('.chip').forEach(c=>c.classList.remove('on'));el.classList.add('on');render();}
function setSort(v){sortBy=v;render();}
function toggleCE(cid){document.getElementById('ce-'+cid)?.classList.toggle('open');}
function saveCycle(name){
  const cid=cEscId(name);
  const v=parseInt(document.getElementById('ci-'+cid)?.value);
  if(!v||v<1)return;
  manualCycles[name]=v;
  localStorage.setItem('hm_manual_cycles',JSON.stringify(manualCycles));
  buildItems(lastRows);render();
  showToast(`${name} のサイクルを ${v}日 に設定しました`);
}
function resetCycle(name){
  delete manualCycles[name];
  localStorage.setItem('hm_manual_cycles',JSON.stringify(manualCycles));
  buildItems(lastRows);render();
  showToast(`${name} を自動計算に戻しました`);
}
function showToast(msg){const t=document.getElementById('toast');t.textContent=msg;t.classList.add('on');setTimeout(()=>t.classList.remove('on'),2400);}
function esc(s){return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;')}
function cEscId(s){return s.replace(/[^a-zA-Z0-9]/g,'_')}
function cEscN(s){return s.replace(/\\/g,'\\\\').replace(/'/g,"\\'")}

doRefresh();

// PWA Service Worker登録
if('serviceWorker' in navigator){
  window.addEventListener('load', () => {
    navigator.serviceWorker.register('./sw.js');
  });
}
</script>
</body>
</html>
[manifest.json](https://github.com/user-attachments/files/29453112/manifest.json)
{
  "name": "ヘアメ室 消耗品ストック",
  "short_name": "消耗品ストック",
  "description": "消耗品の在庫を管理してAmazonへショートカット",
  "start_url": "./index.html",
  "display": "standalone",
  "background_color": "#F5F4F0",
  "theme_color": "#256B43",
  "orientation": "portrait",
  "icons": [
    {
      "src": "icon-192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "icon-512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}
const CACHE_NAME = 'haame-stock-v1';
const ASSETS = [
  './index.html',
  './manifest.json'
];

self.addEventListener('install', e => {
  e.waitUntil(
    caches.open(CACHE_NAME).then(cache => cache.addAll(ASSETS))
  );
});

self.addEventListener('activate', e => {
  e.waitUntil(
    caches.keys().then(keys =>
      Promise.all(keys.filter(k => k !== CACHE_NAME).map(k => caches.delete(k)))
    )
  );
});

self.addEventListener('fetch', e => {
  e.respondWith(
    fetch(e.request).catch(() => caches.match(e.request))
  );
});
<img width="192" height="192" alt="icon-192" src="https://github.com/user-attachments/assets/46cc6a48-7d3f-4470-bc9f-3e44c878ebca" />
<img width="512" height="512" alt="icon-512" src="https://github.com/user-attachments/assets/fa7b3068-90e7-43d8-a08d-699147a20342" />
