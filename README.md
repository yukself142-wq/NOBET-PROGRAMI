# NOBET-PROGRAMI
Öğretmen Nöbet Programı
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Nöbetçi Öğretmen Ders Görevlendirme</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Figtree:wght@400;600;800&display=swap" rel="stylesheet">
<style>
:root{--bg:#EEF2F5;--card:#fff;--ink:#16222E;--mut:#5B6B7A;--line:#D5DDE4;--acc:#1F6F5C;--onacc:#fff;--t:#E1F1EB;--a:#FCE8D8;--at:#9A3412;--warn:#B42318;--cl:#E4E9EE;--clt:#64748B;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#12181E;--card:#1B242C;--ink:#E8EEF2;--mut:#9AABB8;--line:#2F3B45;--acc:#5FC3A5;--onacc:#0B1A15;--t:#17342B;--a:#3A2417;--at:#F3A877;--warn:#FF8A80;--cl:#25303A;--clt:#94A3B8}}
:root[data-theme="dark"]{--bg:#12181E;--card:#1B242C;--ink:#E8EEF2;--mut:#9AABB8;--line:#2F3B45;--acc:#5FC3A5;--onacc:#0B1A15;--t:#17342B;--a:#3A2417;--at:#F3A877;--warn:#FF8A80;--cl:#25303A;--clt:#94A3B8}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.45 Figtree,system-ui,"Segoe UI",sans-serif}
main{max-width:1260px;margin:0 auto;padding:20px 16px 48px;position:relative}
.credit{position:absolute;top:6px;right:16px;font-size:13px;font-weight:600;color:var(--mut);text-align:right;z-index:1}
h1{font-size:26px;font-weight:800;margin:0 0 4px;letter-spacing:-.02em}
.sub{color:var(--mut);margin:0 0 16px}
.card{background:var(--card);border:1px solid var(--line);border-radius:10px;padding:16px;margin-bottom:16px}
.gh{display:flex;align-items:baseline;gap:8px;margin:0 0 8px;font-size:17px;font-weight:800;flex-wrap:wrap}
.gh i{font-style:normal;font-weight:400;font-size:13px;color:var(--mut)}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:end}
label{display:flex;flex-direction:column;font-size:14px;color:var(--mut);gap:4px}
label.grow{flex:1 1 260px}
input,select{font:inherit;padding:8px 10px;border:1px solid var(--line);border-radius:6px;background:var(--bg);color:var(--ink);min-width:0}
label.grow input{width:100%}
button.p{background:var(--acc);color:var(--onacc);border:0;border-radius:6px;padding:9px 16px;font:inherit;font-weight:600;cursor:pointer}
button.s{background:none;color:var(--ink);border:1px solid var(--line);border-radius:6px;padding:8px 14px;font:inherit;cursor:pointer}
button:focus-visible,input:focus-visible,select:focus-visible{outline:3px solid var(--acc);outline-offset:1px}
.hint{font-size:14px;color:var(--mut);margin:8px 0 0}
.chips{display:flex;flex-wrap:wrap;gap:8px;margin-top:10px}
.chip{display:flex;align-items:center;gap:6px;background:var(--a);color:var(--at);border-radius:8px;padding:6px 8px;font-size:14px;font-weight:600;flex-wrap:wrap}
.chip select{padding:2px 4px;font-size:13px}
.x{background:none;border:0;color:inherit;font-size:18px;cursor:pointer;padding:0 4px}
.sc{overflow-x:auto}
table{border-collapse:collapse;width:100%;min-width:680px}
th,td{border:1px solid var(--line);padding:7px 9px;text-align:left;font-size:14px;vertical-align:top}
th{background:var(--bg)}
small{display:block;color:var(--mut);font-weight:400}
tr.miss td{background:var(--a)}
td select{width:100%}
.warn{border-left:4px solid var(--warn);padding:8px 12px;margin:10px 0;background:var(--card)}
.duty{display:grid;grid-template-columns:minmax(170px,1.2fr) auto 36px;gap:6px 12px;align-items:center;padding:6px 0;border-top:1px solid var(--line)}
.duty:first-child{border-top:0}
.duty b{font-weight:600}.duty small{display:inline;margin-left:6px}
.tm{grid-template-columns:minmax(170px,1.2fr) auto 36px}.dcs{display:flex;gap:4px;flex-wrap:wrap}
.dc{border:1px solid var(--line);background:var(--card);color:var(--ink);border-radius:6px;padding:3px 9px;font:inherit;font-size:13px;cursor:pointer}.dc.on{background:var(--acc);color:var(--onacc);border-color:var(--acc)}
summary{cursor:pointer;font-weight:800;font-size:17px}
.ph{display:none;text-align:center;font-size:18px;margin-bottom:10px}
[hidden]{display:none!important}

/* Saat kapatma çubuğu */
.pbar{display:flex;align-items:center;gap:6px;flex-wrap:wrap;margin:10px 0 12px;padding:8px 10px;background:var(--bg);border:1px solid var(--line);border-radius:8px;font-size:13px}
.pbar b{font-weight:600;margin-right:4px}
.pbtn{border:1px solid var(--line);background:var(--card);color:var(--ink);border-radius:6px;padding:4px 9px;font:inherit;font-size:13px;font-weight:600;cursor:pointer;min-width:34px;text-align:center}
.pbtn.off{background:var(--warn);color:#fff;border-color:var(--warn);text-decoration:line-through}

/* PDF Şablon Tablosu */
.tpl{min-width:980px;table-layout:fixed}
.tpl th,.tpl td{border:1px solid var(--line);padding:5px 4px;text-align:center;vertical-align:middle;font-size:12px;line-height:1.25}
.tpl th{background:var(--bg);font-weight:700}
.tpl th.day-hdr{font-size:14px;padding:6px}
.tpl th.p-hdr{font-size:11px;font-weight:600}
.tpl th.p-hdr.off{background:var(--a);color:var(--at)}
.tpl th.p-hdr span{display:block;font-weight:400;color:var(--mut);font-size:10px}
.tpl th.p-hdr.off span{color:var(--at)}
.tpl col.c-idx{width:30px}
.tpl col.c-name{width:148px}
.tpl col.c-act{width:32px}
.tpl td.idx{font-weight:600;color:var(--mut)}
.tpl td.tname{text-align:left;padding:6px 8px;font-weight:700;font-size:12px;word-break:break-word}
.tpl td.tname small{font-size:11px;margin-top:2px}
.tpl td.cell{position:relative;height:48px;transition:background .12s}
.tpl td.cell.free{cursor:pointer}
.tpl td.cell.free:hover{background:var(--bg)}
.tpl td.cell.free:hover::after{content:"Kapat";font-size:10px;color:var(--mut);font-weight:600}
.tpl td.cell.closed{background:var(--cl);color:var(--clt);cursor:pointer;font-size:10px;font-weight:700;letter-spacing:.02em}
.tpl td.cell.closed.gclosed{cursor:not-allowed;opacity:.85}
.tpl td.cell.closed:not(.gclosed):hover{filter:brightness(.95)}
.tpl td.cell.asg{background:var(--t);color:var(--ink)}
.tpl td.cell.abs{background:var(--a);color:var(--at)}
.tpl td.cell.ibe{color:var(--mut);font-size:11px;font-weight:600}
.tpl td.cell.ibe.open{cursor:pointer;border-style:dashed}
.tpl td.cell.ibe.open:hover{background:var(--bg)}
.c-cls{font-weight:700;font-size:12px}
.c-sub{font-size:11px;color:var(--mut)}
.tpl td.cell.asg .c-sub{color:var(--ink)}
.c-tag{display:inline-block;margin-top:2px;padding:1px 4px;border-radius:4px;background:var(--acc);color:var(--onacc);font-size:9px;font-weight:700;max-width:100%;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.c-abs-lbl{font-size:10px;font-weight:700;color:var(--at)}
.cell-x{position:absolute;top:1px;right:2px;background:none;border:0;color:var(--mut);font-size:14px;line-height:1;cursor:pointer;padding:1px 3px;border-radius:3px}
.cell-x:hover{background:var(--warn);color:#fff}
.legend{display:flex;gap:14px;flex-wrap:wrap;font-size:12px;color:var(--mut);margin-top:8px;align-items:center}
.lg{display:inline-flex;align-items:center;gap:5px}
.lg i{display:inline-block;width:14px;height:14px;border:1px solid var(--line);border-radius:3px}

@page{size:A4 landscape;margin:8mm}
@media print{
 :root:root:root{--bg:#fff;--card:#fff;--ink:#000;--mut:#333;--line:#444;--a:#FCE8D8;--at:#7A2A0B;--t:#E1F1EB;--acc:#1F6F5C;--onacc:#fff;--cl:#ECEFF2;--clt:#555}
 .noprint{display:none!important}
 body.print-tpl .no-tpl-print{display:none!important}
 body{background:#fff}
 main{max-width:none;padding:0}
 .credit{top:0;right:0;font-size:10px;color:#333}
 .card{border:0;padding:0;margin:0 0 12px}
 .ph{display:block;font-size:15px;margin-bottom:6px}
 *{-webkit-print-color-adjust:exact;print-color-adjust:exact}
 table{min-width:0}
 td select{border:0;background:none;appearance:none;padding:0}
 .tpl{width:100%;min-width:0}
 .tpl th,.tpl td{border:1px solid #333;padding:3px 2px;font-size:10px}
 .tpl th.day-hdr{font-size:12px;background:#F3F5F7}
 .tpl th.p-hdr{font-size:9.5px;background:#F3F5F7}
 .tpl th.p-hdr span{font-size:8.5px}
 .tpl col.c-idx{width:22px}
 .tpl col.c-name{width:118px}
 .tpl td.tname{font-size:10px;padding:3px 5px}
 .tpl td.tname small{display:none}
 .tpl td.cell{height:38px}
 .c-cls{font-size:10px}
 .c-sub{font-size:9px}
 .c-tag{font-size:8px;padding:0 3px}
 .tpl td.cell.closed{font-size:8.5px}
}
</style>
</head>
<body>
<main>
<div class="credit">Hazırlayan Fatih Yüksel</div>
<h1 class="noprint">Nöbetçi Öğretmen Ders Görevlendirme</h1>
<p class="sub noprint">Gelmeyen öğretmenlerin derslerini, o gün nöbetçi olan ve o saatte boş olan öğretmenlere eşit biçimde otomatik dağıtır.</p>
<div class="card noprint">
<div class="row">
<label>Tarih<input type="date" id="dt"></label>
<label class="grow">Gelmeyen öğretmen<input id="ai" list="tl" placeholder="Adını yazın veya listeden seçin" autocomplete="off"></label>
<button class="p" onclick="addAbs()">Ekle</button>
</div>
<datalist id="tl"></datalist>
<p class="hint" id="msg">Gün içinde yeni bir öğretmen gelmezse onu da ekleyin; mevcut görevlendirmeler korunur, yalnızca kalan boş dersler eşit şekilde dağıtılır.</p>
<div class="chips" id="abs"></div>
</div>
<div class="warn" id="wk" hidden>Hafta sonu için ders programı yok. Lütfen hafta içi bir tarih seçin.</div>
<div id="main">
<div class="card">
<div class="ph" id="ph"></div>
<div class="gh">Nöbetçi öğretmenler · Dağıtım şablonu <i id="ds"></i></div>
<div class="pbar noprint" id="pbar"></div>
<div class="sc"><table class="tpl" id="tpl"></table></div>
<div class="legend noprint">
<span class="lg"><i style="background:var(--card)"></i> Boş (tıklayarak kapatın)</span>
<span class="lg"><i style="background:var(--t)"></i> Atanan nöbet dersi</span>
<span class="lg"><i style="background:var(--cl)"></i> Kapalı saat (tıklayarak açın)</span>
<span class="lg"><i style="background:var(--a)"></i> Gelmedi</span>
<span class="lg">🔒 Kilitli saat (Baştan dağıt değiştirmez)</span>
</div>
<p class="hint" id="extn" hidden></p>
<div class="row noprint" style="margin-top:12px">
<button class="p" onclick="assign(false);render()">Boş kalanları ata</button>
<button class="s" onclick="assign(true);render()" title="Kilitli saatler korunur, diğerleri yeniden dağıtılır">Baştan dağıt</button>
<button class="s" onclick="cpTpl()">Şablonu kopyala (Excel)</button>
<button class="s" onclick="printTpl()">Şablonu Yazdır / PDF</button>
<button class="s" onclick="try{window.print()}catch(e){}">Tümünü Yazdır</button>
<button class="s" onclick="jpegTpl()" title="Dağıtım şablonunu resim (JPEG) olarak indirir; telefonda paylaşma menüsü açılabilir">JPEG indir</button>
</div>
<div class="row noprint" style="margin-top:12px">
<label class="grow">Ek nöbetçi ekle<input id="xi" list="tl" placeholder="Nöbet listesinde olmayan bir öğretmen" autocomplete="off"></label>
<button class="s" onclick="addEx()">Ekle</button>
</div>
<div class="chips noprint" id="rm"></div>
<label class="noprint" style="flex-direction:row;align-items:center;gap:8px;margin-top:12px"><input type="checkbox" id="ib" onchange="ST.ibe=this.checked;save();assign(false);render()">İBE / SFLK saatindeki öğretmenleri de boş say</label>
</div>

<div class="card no-tpl-print">
<div class="gh">Ders görevlendirmeleri <i id="sm"></i></div>
<div class="sc"><table id="tb"></table></div>
<div class="row noprint" style="margin-top:12px">
<button class="s" onclick="cp()">Görev listesini kopyala (Excel)</button>
</div>
</div>
</div>
<details class="card noprint" id="tm">
<summary>Öğretmen listesi <i id="tmc" style="font-style:normal;font-weight:400;font-size:13px;color:var(--mut)"></i></summary>
<p class="hint">PDF’lerden yüklenen öğretmenler burada. Düğmelerle nöbet günlerini değiştirebilir (dolu gün = nöbetçi), × ile silebilir, yeni öğretmen ekleyebilirsiniz.</p>
<div class="row" style="margin:10px 0"><label class="grow">Yeni öğretmen<input id="tn" placeholder="Ad soyad" autocomplete="off"></label><button class="p" onclick="addT()">Ekle</button><label class="grow">Listede ara<input id="tq" oninput="tmRender()" placeholder="Ad yazın" autocomplete="off"></label></div>
<p class="hint" id="tmsg"></p>
<div id="tml"></div>
<div class="row" style="margin-top:12px"><button class="s" id="rs" onclick="resetT()">PDF’ten yüklenen listeye dön</button></div>
</details>
</main>
<script>
const DATA={"times":[["08:00","08:40"],["08:50","09:30"],["09:40","10:20"],["10:30","11:10"],["11:20","12:00"],["12:45","13:25"],["13:35","14:15"],["14:25","15:05"],["15:15","15:55"],["16:05","16:45"],["16:55","17:35"]],"T":[{"n":"ŞEFİKA KARACA YÜCE","d":[],"s":[[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[["9-E","BİH9","SNF1"],["9-E","BİH9","SNF1"],0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,"İBE","İBE","İBE","İBE","İBE","İBE",0,0]]},{"n":"ŞEBNEM BERBER","d":[],"s":[[0,0,0,0,0,0,0,0,0,0,0],[["12-N","ADD-KİM","KİM"],["12-N","ADD-KİM","KİM"],0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0]]},{"n":"ONUR ÇAKAR","d":[],"s":[[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[["11-E","SERAT11","YİH3A"],["11-E","SERAT11","YİH3A"],["11-E","SERAT11","YİH3A"],["11-E","SERAT11","YİH3A"],["11-E","SERAT11","YİH3A"],["11-E","SERAT11","YİH3A"],0,0,0,0,0],[0,0,"İBE","İBE","İBE","İBE","İBE","İBE",0,0,0]]},{"n":"NEJLA PARLAK","d":[],"s":[[["12-CG","S-PROJE","EDB4"],["12-CG","S-PROJE","EDB4"],0,0,0,0,0,["10-N","BGM10","GÖR"],["10-N","BGM10","GÖR"],0,0],[["10-B","BGM10","GÖR/MÜZ"],["10-B","BGM10","GÖR/MÜZ"],0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,["11-C","BGM11","BED/MÜZ"],["11-C","BGM11","BED/MÜZ"],0,0,0],[["10-D","BGM10","GÖR/MÜZ"],["10-D","BGM10","GÖR/MÜZ"],0,0,0,0,0,0,0,0,0],[["10-A","BGM10","GÖR/MÜZ"],["10-A","BGM10","GÖR/MÜZ"],0,0,0,0,0,0,0,0,0]]},{"n":"HALİL DAK","d":[],"s":[[0,0,0,0,0,0,0,0,["10-C","COĞ10","EDB1"],0,0],[0,0,0,0,0,0,0,["10-C","COĞ10","COĞ"],0,["9-C","COĞ9","SNF2"],0],[0,0,0,0,0,0,0,0,0,0,0],[["9-D","COĞ9","SNF2"],0,0,0,0,0,0,0,["9-A","COĞ9","COĞ"],0,0],[["9-C","COĞ9","SNF2"],0,0,0,0,["9-A","COĞ9","COĞ"],["9-D","COĞ9","SNF2"],0,0,0,0]]},{"n":"SEVİL ATAY","d":[],"s":[[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[["10-F","S-PROJE","EDB5"],["10-F","S-PROJE","EDB5"],0,0,0,0,0,["11-E","S-ALM11","MAT3"],["11-E","S-ALM11","MAT3"],0,0],[0,0,0,0,0,0,0,0,["10-E","S-ALM10","GÖR"],0,0],[["10-D","S-ALM10","MAT3"],["10-D","S-ALM10","MAT3"],0,0,0,0,0,["10-E","S-ALM10","GÖR"],0,0,0]]},{"n":"NEHİR IŞIK","d":[],"s":[[0,0,0,0,0,0,0,0,0,0,0],[["9-N","COĞ9","COĞ"],["9-N","COĞ9","COĞ"],0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[["9-F","COĞ9","COĞ"],["9-F","COĞ9","COĞ"],0,0,0,0,0,0,0,0,0],[["9-G","COĞ9","COĞ"],["9-G","COĞ9","COĞ"],0,0,0,0,0,0,0,0,0]]},{"n":"FATİH YÜKSEL","d":[],"s":[[["10-G","COĞ10","COĞ"],["10-G","COĞ10","COĞ"],0,0,["10-F","COĞ10","COĞ"],["10-F","COĞ10","COĞ"],0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[["10-N","COĞ10","COĞ"],["10-N","COĞ10","COĞ"],0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0]]},{"n":"BÜLENT SÖNMEZ","d":[[0,"Sabah","BAHÇE"]],"s":[[0,["9-A","BGM9","BED"],["9-A","BGM9","BED"],["9-A","S-SPOR","BED"],0,0,0,0,0,0,0],[0,0,["9-G","BGM9","BED/GÖR/MÜZ"],["9-G","BGM9","BED/GÖR/MÜZ"],["9-G","S-SPOR","BED"],["11-E","BGM11","BED/MÜZ"],["11-E","BGM11","BED/MÜZ"],["9-N","S-SPOR","BED"],["9-N","BGM9","BED/GÖR/MÜZ"],["9-N","BGM9","BED/GÖR/MÜZ"],0],[0,0,["9-F","S-SPOR","BED"],["9-F","BGM9","BED/GÖR/MÜZ"],["9-F","BGM9","BED/GÖR/MÜZ"],0,["11-C","BGM11","BED/MÜZ"],["11-C","BGM11","BED/MÜZ"],0,0,0],[0,0,["11-AFG","BGM11","BED/MÜZ"],["11-AFG","BGM11","BED/MÜZ"],["9-C","BGM9","BED/GÖR/MÜZ"],["9-C","BGM9","BED/GÖR/MÜZ"],["9-C","S-SPOR","BED"],0,0,0,0],[0,0,["9-D","S-SPOR","BED"],["9-D","BGM9","BED/GÖR/MÜZ"],["9-D","BGM9","BED/GÖR/MÜZ"],["9-E","S-SPOR","BED"],["9-E","BGM9","MÜZ"],["9-E","BGM9","MÜZ"],0,0,0]]},{"n":"YEŞİM KURAN","d":[[2,"Sabah","3. KAT SAĞ"]],"s":[[["9-F","BİY9","BİY"],["9-F","BİY9","BİY"],["11-AFG","SAĞ11","BİY"],["10-G","S-PROJE","BİY"],["10-G","S-PROJE","BİY"],0,0,0,0,0,0],[["10-A","BİY10","BİY"],["10-A","BİY10","BİY"],["10-G","BİY10","BİY"],["10-G","BİY10","BİY"],["11-E","SAĞ11","BİY"],0,0,0,0,0,0],[0,0,0,0,["9-D","BİY9","BİY"],["9-D","BİY9","BİY"],["9-A","BİY9","BİY"],["9-A","BİY9","BİY"],["9-F","REH","BİY"],0,0],[0,0,0,0,["10-E","BİY10","BİY"],["10-E","BİY10","BİY"],0,["10-C","BİY10","BİY"],["10-C","BİY10","BİY"],0,0],[0,0,0,0,0,0,0,0,0,0,0]]},{"n":"ORKUN TARAKÇI","d":[[0,"Sabah","2. KAT SOL"]],"s":[[0,0,0,0,0,["12-N","ADD-BİY","BİY"],["12-N","ADD-BİY","BİY"],0,["11-N","SAĞ11","BİY"],0,0],[0,0,0,0,0,["9-G","BİY9","BİY"],["9-N","REH","BİY"],["9-C","BİY9","BİY"],["9-C","BİY9","BİY"],0,0],[["10-D","BİY10","BİY"],["10-D","BİY10","BİY"],["10-N","BİY10","BİY"],["10-N","BİY10","BİY"],["11-C","SAĞ11","TAR1"],0,0,0,0,0,0],[["10-B","BİY10","BİY"],["10-B","BİY10","BİY"],["10-F","BİY10","BİY"],["10-F","BİY10","BİY"],0,0,0,0,0,0,0],[["9-E","BİY9","BİY"],["9-E","BİY9","BİY"],["9-N","BİY9","BİY"],["9-N","BİY9","BİY"],["9-G","BİY9","BİY"],0,0,0,0,0,0]]},{"n":"NİLÜFER ÖZ","d":[[3,"Sabah","ZEMİN KAT SAĞ"]],"s":[[0,0,0,0,["9-E","COĞ9","SNF2"],0,0,["10-B","COĞ10","COĞ"],["10-B","COĞ10","COĞ"],0,0],[0,0,0,0,0,["10-D","COĞ10","COĞ"],["10-D","COĞ10","COĞ"],0,["12-N","ADD-COĞ","COĞ"],["12-N","ADD-COĞ","COĞ"],0],[0,0,0,0,0,["10-A","COĞ10","COĞ"],["10-A","COĞ10","COĞ"],0,["12-N","ADD-COĞ","COĞ"],0,0],[0,0,["10-E","COĞ10","COĞ"],["10-E","COĞ10","COĞ"],0,0,["11-N","S-COĞ11","COĞ"],["11-N","S-COĞ11","COĞ"],["9-E","COĞ9","SNF2"],0,0],[0,0,0,0,0,0,0,0,0,0,0]]},{"n":"BİRSEN YAMAÇ","d":[],"s":[[0,0,0,0,0,0,0,0,0,0,0],[["11-N","S-KURAN","DİN2"],["11-N","S-KURAN","DİN2"],["12-E","DİN12","COĞ"],["12-E","DİN12","COĞ"],0,0,["10-C","DİN10","DİN1"],0,["10-MESEM","M-DİN10","EDB5"],["10-MESEM","M-DİN10","EDB5"],0],[["10-A","DİN10","DİN1"],["10-A","DİN10","DİN1"],0,0,0,0,["11-N","DİN11","DİN1"],["9-C","DİN9","DİN1"],["9-C","DİN9","DİN1"],0,0],[["10-F","DİN10","DİN1"],["10-F","DİN10","DİN1"],["9-C","S-PEYHAY","DİN1"],["11-N","DİN11","DİN1"],0,0,0,0,["9-F","DİN9","DİN2"],0,0],[["9-N","DİN9","DİN2"],["9-N","DİN9","DİN2"],0,0,0,["9-F","DİN9","DİN2"],["10-C","DİN10","DİN1"],["9-D","S-PEYHAY","DİN1"],0,0,0]]},{"n":"TUĞBA TUNÇ","d":[],"s":[[["9-MESEM","M-DİN9","TAR2"],["9-MESEM","M-DİN9","TAR2"],["10-E","DİN10","DİN2"],["9-E","S-PEYHAY","DİN1"],["11-AFG","S-KURAN","DİN2"],["11-AFG","S-KURAN","DİN2"],0,["11-C","DİN11","DİN1"],["9-N","S-PEYHAY","DİN2"],0,0],[["12-CG","DİN12","İNG2"],["12-CG","DİN12","İNG2"],["12-MESEM","M-DİN12","EDB5"],["12-MESEM","M-DİN12","EDB5"],["9-D","DİN9","DİN1"],0,0,0,0,0,0],[["11-E","DİN11","FEL"],["11-E","DİN11","FEL"],0,0,0,["11-C","DİN11","DİN1"],0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[["10-G","DİN10","BED"],["10-G","DİN10","BED"],0,0,["10-E","DİN10","DİN2"],["9-D","DİN9","DİN1"],["11-C","S-KURAN","DİN2"],["11-C","S-KURAN","DİN2"],0,0,0]]},{"n":"MEHMET CANBALIK","d":[[3,"Sabah","1. KAT SOL"]],"s":[[["11-MESEM","M-DİN11","DİN1"],["11-MESEM","M-DİN11","DİN1"],0,0,["12-N","DİN12","DİN1"],["9-A","S-PEYHAY","DİN1"],0,["11-AFG","DİN11","TAR1"],["11-AFG","DİN11","TAR1"],0,0],[["12-AF","DİN12","EDB3"],["12-AF","DİN12","EDB3"],["10-B","DİN10","DİN1"],0,0,["12-N","DİN12","DİN1"],0,["9-G","DİN9","DİN1"],["10-N","DİN10","DİN2"],["10-N","DİN10","DİN2"],0],[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,["9-G","DİN9","DİN1"],["10-B","DİN10","DİN1"],["9-G","S-PEYHAY","DİN1"],0,0],[["9-A","DİN9","DİN1"],["9-A","DİN9","DİN1"],["9-F","S-PEYHAY","DİN2"],["10-D","DİN10","DİN1"],["10-D","DİN10","DİN1"],0,0,0,0,0,0]]},{"n":"SİBEL SALGAR","d":[[2,"Sabah","2. KAT SAĞ"]],"s":[[["10-F","BGM10","GÖR/MÜZ"],["10-F","BGM10","GÖR/MÜZ"],["10-G","BGM10","GÖR/MÜZ"],0,0,0,0,0,0,0,0],[0,0,["9-G","BGM9","BED/GÖR/MÜZ"],["9-G","BGM9","BED/GÖR/MÜZ"],0,["11-E","BGM11","BED/MÜZ"],["11-E","BGM11","BED/MÜZ"],0,0,0,0],[0,0,["10-G","BGM10","GÖR/MÜZ"],["9-F","BGM9","BED/GÖR/MÜZ"],["9-F","BGM9","BED/GÖR/MÜZ"],0,0,0,0,0,0],[0,0,["11-AFG","BGM11","BED/MÜZ"],["11-AFG","BGM11","BED/MÜZ"],["9-C","BGM9","BED/GÖR/MÜZ"],["9-C","BGM9","BED/GÖR/MÜZ"],["10-E","BGM10","GÖR/MÜZ"],["10-E","BGM10","GÖR/MÜZ"],0,0,0],[0,0,0,["9-D","BGM9","BED/GÖR/MÜZ"],["9-D","BGM9","BED/GÖR/MÜZ"],["9-G","REH","TAR2"],["9-E","BGM9","MÜZ"],["9-E","BGM9","MÜZ"],0,0,0]]},{"n":"HÜLYA CEYHAN","d":[[3,"Sabah","BAHÇE"]],"s":[[["11-AFG","FEL11","FEL"],["11-AFG","FEL11","FEL"],["11-C","FEL11","FEL"],["11-C","FEL11","FEL"],0,0,["10-D","FEL10","FEL"],["10-D","FEL10","FEL"],["12-N","ADD-FEL","FEL"],0,0],[["10-F","FEL10","FEL"],["10-F","FEL10","FEL"],["11-E","FEL11","FEL"],["11-E","FEL11","FEL"],["11-N","FEL11","FEL"],["11-N","FEL11","FEL"],0,0,["10-A","FEL10","FEL"],["10-A","FEL10","FEL"],0],[0,0,0,0,0,0,0,0,0,0,0],[["10-E","FEL10","FEL"],["10-C","FEL10","FEL"],["10-C","FEL10","FEL"],0,0,0,0,0,0,0,0],[["10-E","REH","FEL"],["10-E","FEL10","FEL"],["10-G","FEL10","FEL"],["10-G","FEL10","FEL"],["10-B","FEL10","FEL"],["10-B","FEL10","FEL"],["10-N","FEL10","FEL"],["10-N","FEL10","FEL"],0,0,0]]},{"n":"KADER TURAN","d":[],"s":[[["9-D","FİZ9","FİZ"],["9-D","FİZ9","FİZ"],0,["10-E","FİZ10","FİZ"],["10-E","FİZ10","FİZ"],["10-G","FİZ10","FİZ"],["9-A","FİZ9","FİZ"],["9-A","FİZ9","FİZ"],0,0,0],[0,["10-C","FİZ10","FİZ"],["9-C","FİZ9","FİZ"],["9-C","FİZ9","FİZ"],0,0,["12-N","ADD-FİZ","FİZ"],["12-N","ADD-FİZ","FİZ"],["10-B","FİZ10","FİZ"],["10-G","FİZ10","FİZ"],0],[0,0,0,["9-N","FİZ9","FİZ"],["9-N","FİZ9","FİZ"],["10-F","FİZ10","FİZ"],["10-F","FİZ10","FİZ"],["9-E","FİZ9","FİZ"],["9-E","FİZ9","FİZ"],0,0],[0,0,0,0,["9-G","FİZ9","FİZ"],["9-G","FİZ9","FİZ"],0,["10-D","FİZ10","FİZ"],["10-D","FİZ10","FİZ"],0,0],[0,0,["10-A","FİZ10","FİZ"],["10-A","FİZ10","FİZ"],["10-N","FİZ10","FİZ"],["10-N","FİZ10","FİZ"],["10-B","FİZ10","FİZ"],["10-C","FİZ10","FİZ"],0,0,0]]},{"n":"FAHRİYE AKGÜN","d":[[4,"Sabah","3. KAT SAĞ"]],"s":[[0,0,0,["9-N","KİM9","KİM"],["10-D","KİM10","KİM"],["10-D","KİM10","KİM"],["10-B","KİM10","KİM"],["9-D","KİM9","KİM"],["9-D","KİM9","KİM"],0,0],[0,0,0,["9-N","KİM9","KİM"],["10-G","KİM10","KİM"],["10-G","KİM10","KİM"],["9-F","KİM9","KİM"],["9-F","KİM9","KİM"],["10-C","KİM10","KİM"],["10-C","KİM10","KİM"],0],[0,0,0,["10-A","KİM10","KİM"],["10-A","KİM10","KİM"],["9-G","KİM9","KİM"],["9-G","KİM9","KİM"],["10-N","KİM10","KİM"],["10-N","KİM10","KİM"],0,0],[0,0,0,["9-E","KİM9","KİM"],["9-E","KİM9","KİM"],["9-A","KİM9","KİM"],["9-A","KİM9","KİM"],["10-F","KİM10","KİM"],["10-F","KİM10","KİM"],0,0],[0,0,0,["9-C","KİM9","KİM"],["9-C","KİM9","KİM"],["10-E","KİM10","KİM"],["10-E","KİM10","KİM"],["10-B","KİM10","KİM"],0,0,0]]},{"n":"BERNA DOĞAN","d":[[3,"Sabah","ZEMİN KAT SOL"]],"s":[[0,0,0,0,["9-N","İNG9","İNG2"],["9-E","MYBDL9","İNG2"],["9-E","MYBDL9","İNG2"],["10-F","İNG10","İNG1"],["10-F","İNG10","İNG1"],0,0],[0,0,0,0,0,["10-C","İNG10","İNG1"],["10-A","İNG10","İNG1"],["10-A","İNG10","İNG1"],["11-E","İNG11","İNG1"],["11-E","İNG11","İNG1"],0],[0,0,["11-AFG","İNG11","İNG2"],["9-G","İNG9","İNG2"],["9-G","İNG9","İNG2"],["9-E","İNG9","İNG2"],["9-E","İNG9","İNG2"],0,["9-N","İNG9","İNG2"],0,0],[["9-E","İNG9","İNG2"],["9-E","İNG9","İNG2"],0,0,0,0,0,0,["11-AFG","İNG11","İNG2"],0,0],[0,0,["9-G","İNG9","İNG2"],["9-G","İNG9","İNG2"],0,["10-C","İNG10","İNG2"],["9-N","İNG9","İNG2"],["9-N","İNG9","İNG2"],0,0,0]]},{"n":"TUĞBA PAK GÜLEL","d":[[0,"Sabah","ZEMİN KAT SOL"]],"s":[[0,0,["12-AF","İNG12","İNG2"],["12-AF","İNG12","İNG2"],0,0,["9-D","MYBDL9","İNG1"],["10-E","İNG10","İNG2"],["10-E","İNG10","İNG2"],0,0],[0,0,["9-D","İNG9","İNG2"],["9-D","İNG9","İNG2"],["9-F","İNG9","İNG2"],["9-F","İNG9","İNG2"],["10-B","İNG10","İNG2"],["10-B","İNG10","İNG2"],["12-CG","İNG12","İNG2"],["12-CG","İNG12","İNG2"],0],[0,0,0,0,0,["10-E","MYDL10","İNG1"],["10-E","MYDL10","İNG1"],["10-E","MYDL10","İNG1"],["9-D","MYBDL9","İNG1"],0,0],[0,0,0,["9-D","İNG9","İNG2"],["9-D","İNG9","İNG2"],["9-F","İNG9","İNG1"],["9-F","İNG9","İNG1"],["12-E","İNG12","İNG1"],["12-E","İNG12","İNG1"],0,0],[0,0,0,0,0,0,0,0,0,0,0]]},{"n":"ŞEYMA ASLAN","d":[[3,"Sabah","2. KAT SOL"]],"s":[[["11-C","İNG11","İNG1"],["11-C","İNG11","İNG1"],["10-D","İNG10","İNG1"],["10-D","İNG10","İNG1"],["9-A","İNG9","İNG1"],0,0,0,0,0,0],[["10-G","İNG10","İNG1"],["10-G","İNG10","İNG1"],["11-N","İNG11","İNG1"],["11-N","İNG11","İNG1"],["9-C","İNG9","İNG1"],0,0,0,0,0,0],[["9-C","İNG9","İNG1"],["9-C","İNG9","İNG1"],["10-D","MYDL10","İNG1"],["10-D","MYDL10","İNG1"],["10-D","MYDL10","İNG1"],0,0,0,0,0,0],[["9-A","İNG9","İNG1"],["9-A","İNG9","İNG1"],["9-A","İNG9","İNG1"],["9-C","İNG9","İNG1"],0,0,0,0,0,0,0],[["10-N","İNG10","İNG1"],["10-N","İNG10","İNG1"],["12-N","İNG12","İNG1"],["12-N","İNG12","İNG1"],0,0,0,0,0,0,0]]},{"n":"ÖZGÜR ŞEKER","d":[[4,"Sabah","ZEMİN KAT SAĞ"]],"s":[[0,0,0,0,0,["9-N","MAT9","MAT1"],["9-N","MAT9","MAT1"],["9-N","MAT9","MAT1"],0,["11-MESEM","M-MAT11","MAT1"],0],[0,0,0,0,["10-MESEM","M-MAT10","GÖR"],["10-MESEM","M-MAT10","GÖR"],["10-E","MAT10","MAT1"],["10-E","MAT10","MAT1"],["10-E","MAT10","MAT1"],["10-E","MAT10","MAT1"],0],[0,0,0,0,["9-C","MAT9","MAT3"],["9-C","MAT9","MAT3"],["9-N","MAT9","MAT1"],["9-N","MAT9","MAT1"],["10-E","MAT10","MAT1"],0,0],[0,0,0,0,["10-C","MAT10","DİN2"],["10-C","MAT10","DİN2"],["10-C","MAT10","DİN2"],["9-C","MAT9","MAT1"],["9-C","MAT9","MAT1"],0,0],[0,["9-C","MAT9","MAT1"],["10-C","MAT10","MAT3"],["10-C","MAT10","MAT3"],0,0,0,0,0,0,0]]},{"n":"ASLI TUNCA","d":[[0,"Sabah","2. KAT SAĞ"]],"s":[[["9-E","MAT9","MAT3"],["9-E","MAT9","MAT3"],["9-E","MAT9","MAT3"],0,0,0,["9-MESEM","M-MAT9","EDB5"],["9-MESEM","M-MAT9","EDB5"],0,0,0],[0,["9-E","MAT9","MAT3"],["9-E","MAT9","MAT3"],["10-B","MAT10","MAT1"],["10-B","MAT10","MAT1"],["10-B","MAT10","MAT1"],["11-N","S-MAT11","GÖR"],["11-N","S-MAT11","GÖR"],["10-D","MAT10","MAT2"],["10-D","MAT10","MAT2"],0],[0,0,0,0,0,0,0,0,0,0,0],[0,0,["10-B","MAT10","MAT2"],["10-B","MAT10","MAT2"],["10-D","MAT10","MAT2"],["10-D","MAT10","MAT2"],["10-D","MAT10","MAT2"],0,0,0,0],[0,0,0,0,["11-N","S-MAT11","MAT3"],["11-N","S-MAT11","MAT3"],["11-N","S-MAT11","MAT3"],["11-N","S-MAT11","MAT3"],0,0,0]]},{"n":"İLKNUR ŞİMŞEK SATIROĞLU","d":[[3,"Sabah","2. KAT SAĞ"]],"s":[[["12-N","ADD-MAT","MAT2"],["12-N","ADD-MAT","MAT2"],["9-D","MAT9","MAT1"],["9-D","MAT9","MAT1"],["9-D","MAT9","MAT1"],0,0,0,0,0,0],[["9-D","MAT9","MAT2"],["9-D","MAT9","MAT2"],["10-F","MAT10","MAT2"],["12-N","ADD-MAT","MAT3"],["12-N","ADD-MAT","MAT3"],0,0,0,0,0,0],[["12-N","ADD-MAT","MAT2"],["12-N","ADD-MAT","MAT2"],["10-F","MAT10","MAT3"],["10-F","MAT10","MAT3"],["10-N","MAT10","MAT2"],0,0,0,0,0,0],[["10-N","MAT10","MAT3"],["10-N","MAT10","MAT3"],["12-N","ADD-MAT","MAT3"],["12-N","ADD-MAT","MAT3"],["12-N","ADD-MAT","MAT3"],0,0,["9-F","FİZ9","MAT3"],0,0,0],[["10-F","MAT10","MAT2"],["10-F","MAT10","MAT2"],["10-N","MAT10","MAT2"],["10-N","MAT10","MAT2"],["9-F","FİZ9","COĞ"],0,0,0,0,0,0]]},{"n":"İHSAN ONAT","d":[[0,"Sabah","3. KAT SAĞ"]],"s":[[0,0,["9-F","MAT9","MAT2"],["9-F","MAT9","MAT2"],0,["10-A","MAT10","MAT2"],["10-G","MAT10","MAT2"],["10-G","MAT10","MAT2"],["9-A","MAT9","MAT1"],0,0],[0,0,0,["9-F","MAT9","MAT2"],["10-A","MAT10","MAT2"],["10-A","MAT10","MAT2"],["9-G","MAT9","MAT2"],["10-G","MAT10","MAT3"],["10-G","MAT10","MAT3"],0,0],[0,0,0,["9-A","MAT9","MAT1"],["9-A","MAT9","MAT1"],0,0,["10-G","MAT10","MAT2"],["9-G","MAT9","MAT2"],0,0],[0,0,["9-F","MAT9","MAT1"],["9-A","MAT9","MAT1"],["9-A","MAT9","MAT1"],0,0,["9-G","MAT9","MAT2"],0,0,0],[0,0,0,["9-F","MAT9","MAT1"],["10-A","MAT10","MAT1"],["10-A","MAT10","MAT1"],["9-G","MAT9","MAT2"],["9-G","MAT9","MAT2"],0,0,0]]},{"n":"PINAR GÜLLÜ","d":[[0,"Sabah","ZEMİN KAT SAĞ"]],"s":[[["10-F","BGM10","GÖR/MÜZ"],["10-F","BGM10","GÖR/MÜZ"],0,0,["9-MESEM","M-SMÜZ","FEL"],["9-MESEM","M-SMÜZ","FEL"],0,["11-N","S-SANAT","MÜZ"],0,0,0],[0,0,0,["9-E","S-PROJE","EDB4"],["9-E","S-PROJE","EDB4"],0,0,["11-E","S-SANAT","MÜZ"],["9-N","BGM9","BED/GÖR/MÜZ"],["9-N","BGM9","BED/GÖR/MÜZ"],0],[0,0,0,["9-F","BGM9","BED/GÖR/MÜZ"],["9-F","BGM9","BED/GÖR/MÜZ"],0,["11-C","BGM11","BED/MÜZ"],["11-C","BGM11","BED/MÜZ"],["11-C","S-SANAT","GÖR"],0,0],[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,["9-D","BGM9","BED/GÖR/MÜZ"],["9-D","BGM9","BED/GÖR/MÜZ"],0,["9-E","BGM9","MÜZ"],["9-E","BGM9","MÜZ"],0,0,0]]},{"n":"JÜLİDE TUNCA","d":[[4,"Sabah","1. KAT SAĞ"]],"s":[[["12-AF","S-PROJE","MAT1"],["9-A","BGM9","BED"],["9-A","BGM9","BED"],["11-AFG","S-SANAT","GÖR"],["10-C","BGM10","GÖR/MÜZ"],["10-C","BGM10","GÖR/MÜZ"],["11-N","BGM11","MÜZ"],["10-N","BGM10","GÖR"],["10-N","BGM10","GÖR"],0,0],[["10-B","BGM10","GÖR/MÜZ"],["10-B","BGM10","GÖR/MÜZ"],["12-AF","S-PROJE","MAT1"],0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[["10-D","BGM10","GÖR/MÜZ"],["10-D","BGM10","GÖR/MÜZ"],0,0,["9-C","BGM9","BED/GÖR/MÜZ"],["9-C","BGM9","BED/GÖR/MÜZ"],["10-E","BGM10","GÖR/MÜZ"],["10-E","BGM10","GÖR/MÜZ"],["11-N","BGM11","MÜZ"],0,0],[["10-A","BGM10","GÖR/MÜZ"],["10-A","BGM10","GÖR/MÜZ"],0,0,0,0,0,0,0,0,0]]},{"n":"GÜNSELİ KABATAŞ","d":[[4,"Sabah","2. KAT SOL"]],"s":[[0,0,0,0,0,0,0,0,0,0,["9-MESEM","M-UTAR9",""]],[["9-G","TAR9","TAR1"],["9-G","TAR9","TAR1"],["12-N","ADD-TAR","TAR2"],0,["12-E","İNK12","TAR2"],["12-E","İNK12","TAR2"],["10-G","TAR10","FEL"],0,["9-F","TAR9","TAR1"],["9-F","TAR9","TAR1"],0],[["10-E","S-TRKSOS","TAR1"],["9-D","TAR9","TAR2"],["9-C","TAR9","TAR1"],["9-C","TAR9","TAR1"],0,0,0,0,0,0,0],[["12-N","ADD-TAR","TAR2"],["12-N","ADD-TAR","TAR2"],["9-D","TAR9","TAR1"],0,0,0,0,0,0,0,0],[["12-N","ADD-TAR","TAR2"],["12-N","ADD-TAR","TAR2"],["9-C","REH","COĞ"],0,0,0,0,["10-G","TAR10","TAR2"],0,0,0]]},{"n":"TOLGA BOY","d":[],"s":[[["9-A","TAR9","TAR1"],["12-AF","İNK12","TAR1"],0,0,["11-N","S-TAR11","TAR2"],["10-B","S-TRKSOS","TAR2"],0,["12-N","İNK12","TAR2"],["9-E","DİN9","DİN1"],0,0],[["9-E","DİN9","DİN1"],0,["10-A","TAR10","TAR1"],["10-A","TAR10","TAR1"],["12-AF","İNK12","TAR1"],0,["10-N","TAR10","TAR1"],["10-N","TAR10","TAR1"],["12-E","S-AHİLİK","TAR2"],["9-A","TAR9","DİN1"],0],[["11-C","TAR11","DİN2"],["11-C","TAR11","DİN2"],["10-A","S-TRKSOS","TAR2"],0,0,["11-N","S-TAR11","TAR2"],["12-N","S-AHİLİK","TAR1"],["12-N","İNK12","TAR2"],0,0,0],[["11-AFG","TAR11","TAR1"],["11-AFG","TAR11","TAR1"],0,0,["10-F","S-TRKSOS","TAR2"],["10-N","S-TRKSOS","TAR2"],0,0,0,0,0],[["10-C","TAR10","TAR1"],["10-C","TAR10","TAR1"],["10-D","S-TRKSOS","TAR2"],0,["10-G","S-TRKSOS","TAR2"],0,0,0,0,0,0]]},{"n":"ZEHRA ÇINAR DURAN","d":[[1,"Sabah","BAHÇE"]],"s":[[0,0,["12-CG","S-AHİLİK","TAR1"],0,["10-B","TAR10","TAR1"],["10-E","TAR10","TAR1"],["10-E","TAR10","TAR1"],0,0,0,0],[["10-C","S-TRKSOS","TAR2"],0,0,0,["12-MESEM","M-AHİ12","COĞ"],0,["12-CG","İNK12","TAR2"],["12-CG","İNK12","TAR2"],0,["12-AF","S-AHİLİK","TAR2"],["10-MESEM","M-UİNK10",""]],[0,0,0,0,0,["9-N","TAR9","TAR1"],0,["10-F","TAR10","TAR1"],["10-F","TAR10","TAR1"],0,0],[0,0,0,0,["11-N","TAR11","TAR1"],["11-N","TAR11","TAR1"],["11-E","TAR11","TAR1"],["11-E","TAR11","TAR1"],["10-B","TAR10","TAR1"],0,0],[0,0,["9-E","TAR9","TAR1"],["9-E","TAR9","TAR1"],["9-N","TAR9","TAR1"],0,["10-D","TAR10","TAR1"],["10-D","TAR10","TAR1"],0,0,0]]},{"n":"DERMAN AKAR","d":[[4,"Sabah","ZEMİN KAT SOL"]],"s":[[0,0,["10-F","TDE10","EDB2"],["10-F","TDE10","EDB2"],["11-C","TDE11","EDB4"],["11-C","TDE11","EDB4"],["10-C","S-PROJE","EDB4"],["10-C","S-PROJE","EDB4"],0,0,0],[0,0,["10-C","TDE10","EDB2"],["10-C","TDE10","EDB2"],["10-C","TDE10","EDB2"],["9-C","S-PROJE","EDB5"],["9-C","S-PROJE","EDB5"],["10-D","S-KLAHMET","EDB2"],0,0,0],[0,0,["11-C","TDE11","EDB4"],["11-C","TDE11","EDB4"],0,["9-A","TDE9","EDB1"],["9-D","S-PROJE","EDB4"],["9-D","S-PROJE","EDB4"],0,0,0],[0,0,0,["10-C","TDE10","EDB2"],0,["10-F","TDE10","EDB2"],["10-F","TDE10","EDB2"],["9-A","TDE9","EDB1"],0,0,0],[0,0,["9-A","TDE9","EDB1"],["9-A","TDE9","EDB1"],["9-A","TDE9","EDB1"],0,0,0,0,0,0]]},{"n":"GÖZDE ÇUHADAR","d":[[2,"Sabah","3. KAT SOL"]],"s":[[["10-E","TDE10","EDB5"],["10-E","TDE10","EDB5"],["9-MESEM","M-TDE9","EDB5"],["9-MESEM","M-TDE9","EDB5"],0,["9-D","TDE9","EDB1"],0,0,0,0,0],[["9-C","TDE9","EDB1"],["9-C","TDE9","EDB1"],0,0,0,["10-E","S-KLAHMET","EDB2"],0,0,0,0,0],[["10-G","TDE10","EDB2"],["10-G","TDE10","EDB2"],0,0,0,0,["9-C","TDE9","EDB1"],0,0,0,0],[["9-C","TDE9","EDB1"],["9-C","TDE9","EDB1"],["10-N","S-PROJE","EDB4"],["10-N","S-PROJE","EDB4"],0,["9-D","TDE9","EDB1"],["9-D","TDE9","EDB1"],0,0,0,0],[["9-D","TDE9","EDB1"],["9-D","TDE9","EDB1"],["10-E","TDE10","EDB2"],["10-E","TDE10","EDB2"],0,["10-G","TDE10","EDB2"],["10-G","TDE10","EDB2"],0,0,0,0]]},{"n":"LEMAN ERLER","d":[[4,"Sabah","BAHÇE"]],"s":[[0,0,0,0,["10-N","TDE10","EDB2"],["10-N","TDE10","EDB2"],0,["12-E","TDE12","EDB3"],["12-E","TDE12","EDB3"],0,0],[0,0,["12-CG","TDE12","DİN2"],["12-CG","TDE12","DİN2"],["12-CG","TDE12","DİN2"],["12-CG","TDE12","DİN2"],["12-E","TDE12","EDB3"],["12-E","TDE12","EDB3"],["9-G","TDE9","EDB1"],["9-G","TDE9","EDB1"],0],[0,0,0,0,0,["10-N","TDE10","EDB2"],["10-N","TDE10","EDB2"],["9-G","TDE9","EDB1"],0,0,0],[0,0,["9-G","TDE9","EDB1"],["9-G","TDE9","EDB1"],["10-B","REH","EDB5"],["10-B","S-PROJE","EDB4"],["10-B","S-PROJE","EDB4"],0,0,0,0],[["10-B","TDE10","EDB4"],["10-B","TDE10","EDB4"],["10-B","TDE10","EDB4"],["10-B","TDE10","EDB4"],0,0,0,0,0,0,0]]},{"n":"ÖZLEM DEMİREL BARTAN","d":[[2,"Sabah","BAHÇE"]],"s":[[["9-N","TDE9","EDB1"],["9-N","TDE9","EDB1"],["9-N","S-PROJE","EDB4"],["12-CG","S-KLAHMET","EDB1"],["10-A","S-PROJE","EDB1"],0,["11-AFG","REH","EDB1"],["9-E","TDE9","EDB1"],0,0,0],[0,0,["9-N","S-PROJE","EDB3"],0,["9-N","TDE9","EDB1"],["9-N","TDE9","EDB1"],["10-MESEM","M-TDE10","EDB1"],["10-MESEM","M-TDE10","EDB1"],0,0,0],[0,0,["9-E","TDE9","EDB1"],["9-E","TDE9","EDB1"],["9-E","TDE9","EDB1"],0,0,0,0,0,0],[0,0,["9-E","TDE9","EDB2"],0,["11-AFG","TDE11","EDB3"],["11-AFG","TDE11","EDB3"],["11-AFG","TDE11","EDB3"],["11-AFG","TDE11","EDB3"],0,0,0],[0,0,0,0,0,["9-N","TDE9","EDB1"],["10-A","S-PROJE","EDB5"],["10-A","S-KLAHMET","EDB2"],0,0,0]]},{"n":"RABİA DEMİR","d":[],"s":[[0,0,0,0,0,0,["10-A","TDE10","EDB2"],["10-A","TDE10","EDB2"],["10-A","REH","EDB4"],0,["11-MESEM","M-UTDE11",""]],[0,0,0,0,0,["12-AF","TDE12","EDB4"],["12-AF","TDE12","EDB4"],["12-AF","TDE12","EDB4"],["12-AF","TDE12","EDB4"],["10-B","S-KLAHMET","EDB2"],["12-MESEM","M-UTDE12",""]],[0,0,0,0,["12-N","TDE12","EDB3"],["12-N","TDE12","EDB3"],0,["10-A","TDE10","EDB2"],["10-A","TDE10","EDB2"],0,0],[0,0,0,0,0,0,0,["12-N","S-KLAHMET","EDB5"],["11-E","S-KLAHMET","EDB2"],0,0],[0,0,0,0,["10-C","S-KLAHMET","EDB2"],0,["12-N","TDE12","EDB3"],["12-N","TDE12","EDB3"],0,0,0]]},{"n":"SONGÜL KAÇAR","d":[[2,"Sabah","ZEMİN KAT SAĞ"]],"s":[[0,0,["12-N","ADD-TDE","EDB3"],["12-N","ADD-TDE","EDB3"],0,["11-N","S-TDE11","EDB3"],0,0,["10-G","S-KLAHMET","EDB2"],0,0],[0,0,0,0,0,0,0,0,0,0,0],[0,0,["12-N","ADD-TDE","EDB3"],["12-N","ADD-TDE","EDB3"],0,0,0,["11-N","TDE11","EDB3"],["11-N","TDE11","EDB3"],0,0],[["11-N","REH","EDB4"],["11-N","S-TDE11","EDB3"],["11-N","S-TDE11","EDB3"],["9-F","S-PROJE","FEL"],["9-F","S-PROJE","FEL"],["12-N","S-PROJE","EDB5"],["12-N","S-PROJE","EDB5"],0,["12-N","ADD-TDE","EDB3"],0,0],[["11-N","S-TDE11","EDB3"],["11-N","S-TDE11","EDB3"],["11-N","TDE11","EDB3"],["11-N","TDE11","EDB3"],["12-N","ADD-TDE","EDB3"],["12-N","ADD-TDE","EDB3"],["9-A","S-PROJE","EDB4"],["9-A","S-PROJE","EDB4"],0,0,0]]},{"n":"TUĞBA ÇAKMAK","d":[[0,"Sabah","BAHÇE"]],"s":[[["10-D","TDE10","EDB2"],["10-D","TDE10","EDB2"],0,0,0,0,["11-C","S-PROJE","EDB3"],0,["10-D","REH","EDB5"],["12-E","S-KLAHMET","EDB5"],0],[["11-E","TDE11","EDB4"],["11-E","TDE11","EDB4"],["9-F","TDE9","EDB1"],["12-AF","S-KLAHMET","EDB3"],0,0,0,0,0,0,0],[["9-F","TDE9","EDB1"],["9-F","TDE9","EDB1"],["11-E","TDE11","EDB2"],["11-E","TDE11","EDB2"],["10-F","S-KLAHMET","EDB2"],0,0,0,0,0,0],[["9-G","S-PROJE","EDB5"],["9-G","S-PROJE","EDB5"],["10-D","TDE10","EDB5"],["10-D","TDE10","EDB5"],["10-N","S-KLAHMET","EDB2"],0,0,0,0,0,0],[0,0,0,0,0,["11-C","S-PROJE","EDB4"],["9-F","TDE9","EDB1"],["9-F","TDE9","EDB1"],0,0,0]]},{"n":"BENGÜ ÜLKE BURSA","d":[],"s":[[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0]]},{"n":"DİLARA DEMİR","d":[],"s":[[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0]]},{"n":"BURCU GÖÇEN","d":[[0,"Sabah","3. KAT SOL"]],"s":[["SFLK","SFLK","SFLK","SFLK","SFLK","SFLK",["12-AF ATH","S-YEMHAZ12","ATH2"],["12-AF ATH","S-YEMHAZ12","ATH2"],["12-AF ATH","S-YEMHAZ12","ATH2"],["12-AF ATH","S-YEMHAZ12","ATH2"],["12-AF ATH","S-YEMHAZ12","ATH2"]],[["9-A","TBT9","ATH2/SNF1"],["9-A","TBT9","ATH2/SNF1"],["9-A","TBT9","ATH2/SNF1"],["9-A","TBT9","ATH2/SNF1"],["9-A","TMLİLT9","ATH2/SNF1"],["9-A","TMLİLT9","ATH2/SNF1"],["9-A","TMLİLT9","ATH2/SNF1"],["9-A","MGA9","ATH2/SNF1"],["9-A","MGA9","ATH2/SNF1"],0,0],[0,"SFLK","SFLK","SFLK","SFLK",["11-AFG ATH","YESDH11","ATH1"],["11-AFG ATH","YESDH11","ATH1"],["11-AFG ATH","YESDH11","ATH1"],["11-AFG ATH","YESDH11","ATH1"],0,0],[["10-A","ZARALŞ10","ATH1/ATH2"],["10-A","ZARALŞ10","ATH1/ATH2"],["10-A","ATUYG10","ATH1/ATH2"],["10-A","ATUYG10","ATH1/ATH2"],["10-A","ATUYG10","ATH1/ATH2"],["10-A","ATUYG10","ATH1/ATH2"],["10-A","ATUYG10","ATH1/ATH2"],["10-A","ATUYG10","ATH1/ATH2"],["10-A","ATUYG10","ATH1/ATH2"],0,0],["İBE","İBE","İBE","İBE","İBE","İBE","İBE",0,0,0,0]]},{"n":"YELİZ UYGUN","d":[[2,"Sabah","1. KAT SOL"]],"s":[[["10-A","BES10","ATH1/ATH2"],["10-A","BES10","ATH1/ATH2"],["10-A","BES10","ATH1/ATH2"],["10-A","BES10","ATH1/ATH2"],"SFLK","SFLK",0,0,0,0,0],[["11-AFG ATH","ATLUYG11","ATH1"],["11-AFG ATH","ATLUYG11","ATH1"],["11-AFG ATH","ATLUYG11","ATH1"],["11-AFG ATH","ATLUYG11","ATH1"],["11-AFG ATH","ATLUYG11","ATH1"],["11-AFG ATH","ATLUYG11","ATH1"],["11-AFG ATH","ATLUYG11","ATH1"],["11-AFG ATH","S-TOP11","ATH1"],["11-AFG ATH","S-TOP11","ATH1"],["11-AFG ATH","S-TOP11","ATH1"],0],[["9-A","SHG9","ATH1/ATH2"],["9-A","SHG9","ATH1/ATH2"],["9-A","SHG9","ATH1/ATH2"],["11-AFG ATH","TBTK11","ATH1"],["11-AFG ATH","TBTK11","ATH1"],"SFLK","SFLK","SFLK","SFLK",0,0],["İBE","İBE","İBE","İBE","İBE","İBE","İBE","İBE",0,0,0],[["11-AFG ATH","S-YTM11","ATH2"],["11-AFG ATH","S-YTM11","ATH2"],["11-AFG ATH","S-YTM11","ATH2"],["11-AFG ATH","S-YTM11","ATH2"],["11-AFG ATH","ÇGSDH11","ATH2"],["11-AFG ATH","ÇGSDH11","ATH2"],["11-AFG ATH","ÇGSDH11","ATH2"],["11-AFG ATH","ÇGSDH11","ATH2"],0,0,0]]},{"n":"HACER DURAN","d":[[2,"Sabah","2. KAT SOL"]],"s":[[["10-A","BES10","ATH1/ATH2"],["10-A","BES10","ATH1/ATH2"],["10-A","BES10","ATH1/ATH2"],["10-A","BES10","ATH1/ATH2"],["12-AF ATH","S-SOFDÜZ12","ATH2"],["12-AF ATH","S-SOFDÜZ12","ATH2"],"SFLK",0,0,0,0],[["9-A","TBT9","ATH2/SNF1"],["9-A","TBT9","ATH2/SNF1"],["9-A","TBT9","ATH2/SNF1"],["9-A","TBT9","ATH2/SNF1"],["9-A","TMLİLT9","ATH2/SNF1"],["9-A","TMLİLT9","ATH2/SNF1"],["9-A","TMLİLT9","ATH2/SNF1"],["9-A","MGA9","ATH2/SNF1"],["9-A","MGA9","ATH2/SNF1"],0,0],[["9-A","SHG9","ATH1/ATH2"],["9-A","SHG9","ATH1/ATH2"],["9-A","SHG9","ATH1/ATH2"],"SFLK","SFLK","SFLK","SFLK","SFLK",["9-A","REH","SNF1"],0,0],[["10-A","ZARALŞ10","ATH1/ATH2"],["10-A","ZARALŞ10","ATH1/ATH2"],["10-A","ATUYG10","ATH1/ATH2"],["10-A","ATUYG10","ATH1/ATH2"],["10-A","ATUYG10","ATH1/ATH2"],["10-A","ATUYG10","ATH1/ATH2"],["10-A","ATUYG10","ATH1/ATH2"],["10-A","ATUYG10","ATH1/ATH2"],["10-A","ATUYG10","ATH1/ATH2"],0,0],["İBE","İBE","İBE","İBE","İBE","İBE","İBE","İBE",0,0,0]]},{"n":"AYLİN URAL","d":[[1,"Sabah","ZEMİN KAT SOL"]],"s":[[["9-C","MDE9","SNF1/SNF2"],["9-C","MDE9","SNF1/SNF2"],["9-C","MDE9","SNF1/SNF2"],["9-C","MDE9","SNF1/SNF2"],["12-CG ÇGE","S-ÇOCAKT12","ÇGE1"],["12-CG ÇGE","S-ÇOCAKT12","ÇGE1"],["12-CG ÇGE","S-ÇOCAKT12","ÇGE1"],["12-CG ÇGE","S-ÇOCAKT12","ÇGE1"],["12-CG ÇGE","S-SANOY12","ÇGE1"],["12-CG ÇGE","S-SANOY12","ÇGE1"],["12-CG ÇGE","S-SANOY12","ÇGE1"]],["SFLK","SFLK","SFLK","SFLK","SFLK","SFLK",["11-C","S-SANOY11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-SANOY11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-SANOY11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-SANOY11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],0],[0,0,["10-C","OOA10","ÇGE3/ÇGE4"],["10-C","OOA10","ÇGE3/ÇGE4"],["10-C","OOA10","ÇGE3/ÇGE4"],["10-C","OOA10","ÇGE3/ÇGE4"],["10-C","OOA10","ÇGE3/ÇGE4"],["10-C","OOA10","ÇGE3/ÇGE4"],["10-C","OOA10","ÇGE3/ÇGE4"],0,0],[["11-C","EÇPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","EÇPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","EÇPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","EÇPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","EÇPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","EÇPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-ÇEMA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-ÇEMA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-ÇEMA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],0,0],["SFLK","SFLK","SFLK","SFLK","İBE","İBE","İBE",0,0,0,0]]},{"n":"TÜLİN BUDAK","d":[[0,"Sabah","BODRUM KAT"]],"s":[[["10-B","ÇG10","ÇGE1/ÇGE2"],["10-B","ÇG10","ÇGE1/ÇGE2"],["10-B","ÇG10","ÇGE1/ÇGE2"],["10-B","ÇG10","ÇGE1/ÇGE2"],"SFLK","SFLK","SFLK","SFLK",["11-C","REH","MÜZ"],"SFLK","SFLK"],[["11-C","YTKE11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","YTKE11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","YTKE11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","YTKE11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","YTKE11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","YTKE11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-SANOY11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-SANOY11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-SANOY11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-SANOY11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],0],[["10-B","EÇÖEÖ10","ÇGE1/ÇGE2"],["10-B","EÇÖEÖ10","ÇGE1/ÇGE2"],"İBE","İBE","İBE","İBE","İBE","İBE","İBE",0,0],[["11-C","EÇPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","EÇPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","EÇPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","EÇPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","EÇPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","EÇPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-ÇEMA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-ÇEMA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-ÇEMA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],0,0],[["11-C","ÖEPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","ÖEPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","ÖEPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","ÖEPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","ÖEPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],0,0,0,0,0,0]]},{"n":"GÖKÇE ÇİÇEK KÖŞKLÜK","d":[],"s":[[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0]]},{"n":"HEDİYE ŞENKARDAŞ","d":[[1,"Sabah","1. KAT SOL"]],"s":[[["10-C","ÇG10","ÇGE3/ÇGE4"],["10-C","ÇG10","ÇGE3/ÇGE4"],["10-C","ÇG10","ÇGE3/ÇGE4"],["10-C","ÇG10","ÇGE3/ÇGE4"],["9-C","AÇS9","ÇGE2/ÇGE3/ÇGE4"],["9-C","AÇS9","ÇGE2/ÇGE3/ÇGE4"],["9-C","AÇS9","ÇGE2/ÇGE3/ÇGE4"],["9-C","MGA9","ÇGE2/ÇGE3/ÇGE4"],["9-C","MGA9","ÇGE2/ÇGE3/ÇGE4"],0,0],[["11-C","YTKE11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","YTKE11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","YTKE11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","YTKE11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","YTKE11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","YTKE11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],0,0,0,0,0],[["10-B","EÇÖEÖ10","ÇGE1/ÇGE2"],["10-B","EÇÖEÖ10","ÇGE1/ÇGE2"],["10-C","OOA10","ÇGE3/ÇGE4"],["10-C","OOA10","ÇGE3/ÇGE4"],["10-C","OOA10","ÇGE3/ÇGE4"],["10-C","OOA10","ÇGE3/ÇGE4"],["10-C","OOA10","ÇGE3/ÇGE4"],["10-C","OOA10","ÇGE3/ÇGE4"],["10-C","OOA10","ÇGE3/ÇGE4"],0,0],[["10-C","REH","SNF1"],"İBE","İBE","İBE","İBE","İBE","İBE","İBE","İBE",0,0],[["11-C","ÖEPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","ÖEPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","ÖEPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","ÖEPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","ÖEPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["9-C","ÇRS9","ÇGE2/ÇGE3/ÇGE4"],["9-C","ÇRS9","ÇGE2/ÇGE3/ÇGE4"],["9-C","ÇRS9","ÇGE2/ÇGE3/ÇGE4"],0,0,0]]},{"n":"TÜRKAN TÜRKMEN","d":[[1,"Sabah","2. KAT SAĞ"]],"s":[[["10-C","ÇG10","ÇGE3/ÇGE4"],["10-C","ÇG10","ÇGE3/ÇGE4"],["10-C","ÇG10","ÇGE3/ÇGE4"],["10-C","ÇG10","ÇGE3/ÇGE4"],["9-C","AÇS9","ÇGE2/ÇGE3/ÇGE4"],["9-C","AÇS9","ÇGE2/ÇGE3/ÇGE4"],["9-C","AÇS9","ÇGE2/ÇGE3/ÇGE4"],["9-C","MGA9","ÇGE2/ÇGE3/ÇGE4"],["9-C","MGA9","ÇGE2/ÇGE3/ÇGE4"],0,0],[["11-C","YTKE11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","YTKE11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","YTKE11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","YTKE11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","YTKE11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","YTKE11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],0,0,0,0,0],["İBE","İBE","İBE","İBE","İBE","İBE","İBE","İBE",0,0,0],[["11-C","EÇPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","EÇPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","EÇPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","EÇPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","EÇPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","EÇPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-ÇEMA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-ÇEMA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-ÇEMA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],0,0],[["11-C","ÖEPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","ÖEPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","ÖEPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","ÖEPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","ÖEPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["9-C","ÇRS9","ÇGE2/ÇGE3/ÇGE4"],["9-C","ÇRS9","ÇGE2/ÇGE3/ÇGE4"],["9-C","ÇRS9","ÇGE2/ÇGE3/ÇGE4"],0,0,0]]},{"n":"YASEMİN YURTSEVEN","d":[],"s":[[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0]]},{"n":"MİHRİCAN ARALİ","d":[],"s":[[["10-B","ÇG10","ÇGE1/ÇGE2"],["10-B","ÇG10","ÇGE1/ÇGE2"],["10-B","ÇG10","ÇGE1/ÇGE2"],["10-B","ÇG10","ÇGE1/ÇGE2"],0,0,0,0,0,0,0],[["11-C","YTKE11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","YTKE11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","YTKE11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","YTKE11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","YTKE11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","YTKE11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-SANOY11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-SANOY11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-SANOY11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-SANOY11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],0],[["10-C","EÇÖEÖ10","ÇGE3/ÇGE4"],["10-C","EÇÖEÖ10","ÇGE3/ÇGE4"],["10-B","OOA10","ÇGE1/ÇGE2"],["10-B","OOA10","ÇGE1/ÇGE2"],["10-B","OOA10","ÇGE1/ÇGE2"],["10-B","OOA10","ÇGE1/ÇGE2"],["10-B","OOA10","ÇGE1/ÇGE2"],["10-B","OOA10","ÇGE1/ÇGE2"],["10-B","OOA10","ÇGE1/ÇGE2"],0,0],[["11-C","EÇPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","EÇPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","EÇPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","EÇPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","EÇPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","EÇPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-ÇEMA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-ÇEMA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-ÇEMA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],0,0],["İBE","İBE","İBE","İBE","İBE","İBE","İBE","İBE",0,0,0]]},{"n":"ZEYNEP AYKIR","d":[[1,"Sabah","2. KAT SOL"]],"s":[[["9-C","MDE9","SNF1/SNF2"],["9-C","MDE9","SNF1/SNF2"],["9-C","MDE9","SNF1/SNF2"],["9-C","MDE9","SNF1/SNF2"],["9-C","AÇS9","ÇGE2/ÇGE3/ÇGE4"],["9-C","AÇS9","ÇGE2/ÇGE3/ÇGE4"],["9-C","AÇS9","ÇGE2/ÇGE3/ÇGE4"],["9-C","MGA9","ÇGE2/ÇGE3/ÇGE4"],["9-C","MGA9","ÇGE2/ÇGE3/ÇGE4"],0,0],[0,0,0,0,0,0,["11-C","S-SANOY11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-SANOY11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-SANOY11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","S-SANOY11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],0],[["10-C","EÇÖEÖ10","ÇGE3/ÇGE4"],["10-C","EÇÖEÖ10","ÇGE3/ÇGE4"],["10-B","OOA10","ÇGE1/ÇGE2"],["10-B","OOA10","ÇGE1/ÇGE2"],["10-B","OOA10","ÇGE1/ÇGE2"],["10-B","OOA10","ÇGE1/ÇGE2"],["10-B","OOA10","ÇGE1/ÇGE2"],["10-B","OOA10","ÇGE1/ÇGE2"],["10-B","OOA10","ÇGE1/ÇGE2"],0,0],["İBE","İBE","İBE","İBE","İBE","İBE","İBE","İBE",0,0,0],[["11-C","ÖEPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","ÖEPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","ÖEPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","ÖEPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["11-C","ÖEPA11","ÇGE1/ÇGE2/ÇGE3/ÇGE4"],["9-C","ÇRS9","ÇGE2/ÇGE3/ÇGE4"],["9-C","ÇRS9","ÇGE2/ÇGE3/ÇGE4"],["9-C","ÇRS9","ÇGE2/ÇGE3/ÇGE4"],0,0,0]]},{"n":"ÖZNUR KARAKURT","d":[[1,"Sabah","3. KAT SAĞ"]],"s":[[0,0,0,0,["12-AF GRA","S-PORT12","FOTZ"],["12-AF GRA","S-PORT12","FOTZ"],["12-AF GRA","S-PORT12","FOTZ"],["12-AF GRA","S-PORT12","FOTZ"],["12-AF GRA","S-PORT12","FOTZ"],0,0],[["9-F","MGA9","DES/SNF2"],["9-F","MGA9","DES/SNF2"],0,0,0,0,0,["11-AFG FOT","S-PORHAZ11","FOTZ"],["11-AFG FOT","S-PORHAZ11","FOTZ"],["11-AFG FOT","S-PORHAZ11","FOTZ"],0],[["9-N","TF9","DES/FOTZ"],["9-N","TF9","DES/FOTZ"],["9-N","TF9","DES/FOTZ"],["11-AFG FOT","S-PORHAZ11","FOTZ"],["11-AFG FOT","S-PORHAZ11","FOTZ"],["9-F","TF9","DES/GRA1Z/GRA2"],["9-F","TF9","DES/GRA1Z/GRA2"],["9-F","TF9","DES/GRA1Z/GRA2"],0,0,0],["İBE","İBE","İBE","İBE","İBE","İBE","İBE","İBE",0,0,0],[["11-AFG FOT","ÇEKTEK11","FOTZ"],["11-AFG FOT","ÇEKTEK11","FOTZ"],["11-AFG FOT","ÇEKTEK11","FOTZ"],["11-AFG FOT","ÇEKTEK11","FOTZ"],["11-AFG FOT","ÇEKTEK11","FOTZ"],["11-AFG FOT","ÇEKTEK11","FOTZ"],["11-AFG FOT","ÇEKTEK11","FOTZ"],["11-AFG FOT","ÇEKTEK11","FOTZ"],0,0,0]]},{"n":"MEHMET ALİ KARAR","d":[[2,"Sabah","1. KAT SAĞ"]],"s":[[0,"SFLK","SFLK","SFLK",["9-F","TT9","DES/GRA1Z/GRA2"],["9-F","TT9","DES/GRA1Z/GRA2"],["9-F","TT9","DES/GRA1Z/GRA2"],["9-F","TT9","DES/GRA1Z/GRA2"],["9-F","TT9","DES/GRA1Z/GRA2"],0,0],[["11-AFG FOT","VİDÇEK11","FOTZ"],["11-AFG FOT","VİDÇEK11","FOTZ"],["11-AFG FOT","VİDÇEK11","FOTZ"],["11-AFG FOT","VİDÇEK11","FOTZ"],["11-AFG FOT","VİDÇEK11","FOTZ"],["11-AFG FOT","S-SOSMED11","FOTZ"],["11-AFG FOT","S-SOSMED11","FOTZ"],0,0,0,0],[["9-N","TF9","DES/FOTZ"],["9-N","TF9","DES/FOTZ"],["9-N","TF9","DES/FOTZ"],"SFLK","SFLK",["9-F","TF9","DES/GRA1Z/GRA2"],["9-F","TF9","DES/GRA1Z/GRA2"],["9-F","TF9","DES/GRA1Z/GRA2"],"SFLK",0,0],["İBE","İBE","İBE","İBE",0,0,0,0,0,0,0],[["9-F","PERS9","DES/GRA1Z/GRA2"],["9-F","PERS9","DES/GRA1Z/GRA2"],["10-F FOT","FOTYOR10","DES"],["10-F FOT","FOTYOR10","DES"],["10-F FOT","FOTYOR10","DES"],["10-F FOT","FOTPERS10","DES"],["10-F FOT","FOTPERS10","DES"],["10-F FOT","FOTPERS10","DES"],0,0,0]]},{"n":"MELİS ÇANKAYA","d":[],"s":[[["10-N","PERDES10","DES/FOTZ"],["10-N","PERDES10","DES/FOTZ"],["10-N","PERDES10","DES/FOTZ"],["10-N","PERDES10","DES/FOTZ"],"SFLK","SFLK",["10-N","REH","SNF2"],"SFLK","SFLK","SFLK",0],[["9-F","MGA9","DES/SNF2"],["9-F","MGA9","DES/SNF2"],"SFLK",["10-F FOT","FOTÇEK10","DES"],["10-F FOT","FOTÇEK10","DES"],["10-F FOT","FOTÇEK10","DES"],["10-F FOT","FOTÇEK10","DES"],["10-F FOT","FOTÇEK10","DES"],["10-F FOT","FOTÇEK10","DES"],["10-F FOT","FOTÇEK10","DES"],0],[["11-N","TANGRA11","GRA1Z/GRA2"],["11-N","TANGRA11","GRA1Z/GRA2"],["11-N","TANGRA11","GRA1Z/GRA2"],["11-N","TANGRA11","GRA1Z/GRA2"],["11-N","TANGRA11","GRA1Z/GRA2"],["11-AFG FOT","BİLFOT11","FOTZ"],["11-AFG FOT","BİLFOT11","FOTZ"],["11-AFG FOT","BİLFOT11","FOTZ"],["11-AFG FOT","BİLFOT11","FOTZ"],0,0],["İBE","İBE","İBE","İBE",0,["9-N","MGA9","FOTZ/GRA1Z"],["9-N","MGA9","FOTZ/GRA1Z"],["9-N","PERS9","FOTZ/GRA1Z"],["9-N","PERS9","FOTZ/GRA1Z"],0,0],[0,0,0,0,0,0,0,0,0,0,0]]},{"n":"PELİN DERE","d":[],"s":[[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0],[0,0,0,0,0,0,0,0,0,0,0]]},{"n":"HACI HASAN YILMAZ","d":[[3,"Sabah","3. KAT SAĞ"]],"s":[[["11-N","YAYGRA11","GRA1Z/GRA2"],["11-N","YAYGRA11","GRA1Z/GRA2"],["11-N","YAYGRA11","GRA1Z/GRA2"],["11-N","YAYGRA11","GRA1Z/GRA2"],["9-F","TT9","DES/GRA1Z/GRA2"],["9-F","TT9","DES/GRA1Z/GRA2"],["9-F","TT9","DES/GRA1Z/GRA2"],["9-F","TT9","DES/GRA1Z/GRA2"],["9-F","TT9","DES/GRA1Z/GRA2"],0,0],[["10-N","BGRT10","GRA1Z/GRA2"],["10-N","BGRT10","GRA1Z/GRA2"],["10-N","BGRT10","GRA1Z/GRA2"],["10-N","BGRT10","GRA1Z/GRA2"],["10-N","BGRT10","GRA1Z/GRA2"],["10-N","BGRT10","GRA1Z/GRA2"],"SFLK","SFLK","SFLK","SFLK",0],["İBE","İBE","İBE","İBE","İBE","İBE",0,0,0,0,0],["SFLK","SFLK","SFLK","SFLK","SFLK","SFLK",["10-N","GRDES10","DES/GRA2"],["10-N","GRDES10","DES/GRA2"],["10-N","GRDES10","DES/GRA2"],0,0],[["9-F","PERS9","DES/GRA1Z/GRA2"],["9-F","PERS9","DES/GRA1Z/GRA2"],["10-F GRA","BGRT10","GRA2"],["10-F GRA","BGRT10","GRA2"],["10-F GRA","BGRT10","GRA2"],["10-F GRA","BGRT10","GRA2"],["10-F GRA","BGRT10","GRA2"],["10-F GRA","BGRT10","GRA2"],0,0,0]]},{"n":"AYLA DURSUN","d":[[4,"Sabah","1. KAT SOL"]],"s":[[["11-N","YAYGRA11","GRA1Z/GRA2"],["11-N","YAYGRA11","GRA1Z/GRA2"],["11-N","YAYGRA11","GRA1Z/GRA2"],["11-N","YAYGRA11","GRA1Z/GRA2"],["9-F","TT9","DES/GRA1Z/GRA2"],["9-F","TT9","DES/GRA1Z/GRA2"],["9-F","TT9","DES/GRA1Z/GRA2"],["9-F","TT9","DES/GRA1Z/GRA2"],["9-F","TT9","DES/GRA1Z/GRA2"],["12-AF GRA","S-DİGTAS12","FOTZ"],["12-AF GRA","S-DİGTAS12","FOTZ"]],[["10-N","BGRT10","GRA1Z/GRA2"],["10-N","BGRT10","GRA1Z/GRA2"],["10-N","BGRT10","GRA1Z/GRA2"],["10-N","BGRT10","GRA1Z/GRA2"],["10-N","BGRT10","GRA1Z/GRA2"],["10-N","BGRT10","GRA1Z/GRA2"],0,["10-F GRA","GRDES10","GRA1Z"],["10-F GRA","GRDES10","GRA1Z"],["10-F GRA","GRDES10","GRA1Z"],0],["İBE","İBE","İBE","İBE","İBE","İBE","İBE","İBE",0,0,0],[["9-N","TT9","DES/GRA2"],["9-N","TT9","DES/GRA2"],["9-N","TT9","DES/GRA2"],["9-N","TT9","DES/GRA2"],["9-N","TT9","DES/GRA2"],0,["10-N","GRDES10","DES/GRA2"],["10-N","GRDES10","DES/GRA2"],["10-N","GRDES10","DES/GRA2"],0,0],[["9-F","PERS9","DES/GRA1Z/GRA2"],["9-F","PERS9","DES/GRA1Z/GRA2"],"SFLK","SFLK","SFLK","SFLK","SFLK","SFLK",0,0,0]]},{"n":"BESİME AYLA KARAKILIÇ","d":[[1,"Sabah","1. KAT SAĞ"]],"s":[[["10-N","PERDES10","DES/FOTZ"],["10-N","PERDES10","DES/FOTZ"],["10-N","PERDES10","DES/FOTZ"],["10-N","PERDES10","DES/FOTZ"],"SFLK","SFLK",["10-F","REH","MAT3"],0,0,0,0],[["9-F","MGA9","DES/SNF2"],["9-F","MGA9","DES/SNF2"],"SFLK",["10-F GRA","PERDES10","SNF2"],["10-F GRA","PERDES10","SNF2"],["10-F GRA","PERDES10","SNF2"],["10-F GRA","PERDES10","SNF2"],"SFLK","SFLK","SFLK",0],[["11-N","TANGRA11","GRA1Z/GRA2"],["11-N","TANGRA11","GRA1Z/GRA2"],["11-N","TANGRA11","GRA1Z/GRA2"],["11-N","TANGRA11","GRA1Z/GRA2"],["11-N","TANGRA11","GRA1Z/GRA2"],["9-F","TF9","DES/GRA1Z/GRA2"],["9-F","TF9","DES/GRA1Z/GRA2"],["9-F","TF9","DES/GRA1Z/GRA2"],0,0,0],[["9-N","TT9","DES/GRA2"],["9-N","TT9","DES/GRA2"],["9-N","TT9","DES/GRA2"],["9-N","TT9","DES/GRA2"],["9-N","TT9","DES/GRA2"],["9-N","MGA9","FOTZ/GRA1Z"],["9-N","MGA9","FOTZ/GRA1Z"],["9-N","PERS9","FOTZ/GRA1Z"],["9-N","PERS9","FOTZ/GRA1Z"],0,0],["İBE","İBE","İBE","İBE","İBE","İBE","İBE","İBE",0,0,0]]},{"n":"EMİNE DEMİREL","d":[[0,"Sabah","1. KAT SAĞ"]],"s":[["SFLK","SFLK","SFLK","SFLK","SFLK",0,["9-G","MTAÇ9","MOD2/SNF1"],["9-G","MTAÇ9","MOD2/SNF1"],["9-G","MTAÇ9","MOD2/SNF1"],0,0],[["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],0],[0,0,0,["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],["11-AFG MTT","MODTAS11","MOD1/MOD2"],["11-AFG MTT","MODTAS11","MOD1/MOD2"],["11-AFG MTT","MODTAS11","MOD1/MOD2"],0,0],[0,0,0,"SFLK","SFLK","SFLK","SFLK","SFLK",0,0,0],[["11-AFG MTT","S-EVTTÜ11","MOD1/MOD2"],["11-AFG MTT","S-EVTTÜ11","MOD1/MOD2"],["11-AFG MTT","S-EVTTÜ11","MOD1/MOD2"],["11-AFG MTT","S-EVTTÜ11","MOD1/MOD2"],["11-AFG MTT","S-EVTTÜ11","MOD1/MOD2"],["11-AFG MTT","S-EVTTÜ11","MOD1/MOD2"],["11-AFG MTT","S-EVTTÜ11","MOD1/MOD2"],["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],0,0,0]]},{"n":"NAZAN ÖZYURT","d":[[0,"Sabah","1. KAT SOL"]],"s":[[0,0,0,0,["9-G","MGA9","MOD2/SNF1"],["9-G","MGA9","MOD2/SNF1"],0,0,0,0,0],[["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],0],[["11-AFG","S-PROJE","EDB3"],["11-AFG","S-PROJE","EDB3"],0,["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],["11-AFG MTT","MODTAS11","MOD1/MOD2"],["11-AFG MTT","MODTAS11","MOD1/MOD2"],["11-AFG MTT","MODTAS11","MOD1/MOD2"],0,0],[0,0,0,0,0,0,0,0,0,0,0],[["11-AFG MTT","S-EVTTÜ11","MOD1/MOD2"],["11-AFG MTT","S-EVTTÜ11","MOD1/MOD2"],["11-AFG MTT","S-EVTTÜ11","MOD1/MOD2"],["11-AFG MTT","S-EVTTÜ11","MOD1/MOD2"],["11-AFG MTT","S-EVTTÜ11","MOD1/MOD2"],["11-AFG MTT","S-EVTTÜ11","MOD1/MOD2"],["11-AFG MTT","S-EVTTÜ11","MOD1/MOD2"],["11-AFG MTT","GİYKALAT11","MOD1/MOD2"],0,0,0]]},{"n":"BELMA SEZGİNN","d":[[1,"Sabah","3. KAT SOL"]],"s":[[["9-G","TMTT9","MOD1/MOD2"],["9-G","TMTT9","MOD1/MOD2"],["9-G","TMTT9","MOD1/MOD2"],["9-G","TMTT9","MOD1/MOD2"],["9-G","MGA9","MOD2/SNF1"],["9-G","MGA9","MOD2/SNF1"],["9-G","MTAÇ9","MOD2/SNF1"],["9-G","MTAÇ9","MOD2/SNF1"],["9-G","MTAÇ9","MOD2/SNF1"],["12-CG MTT","S-GÖRMAĞ12","MOD1"],["12-CG MTT","S-GÖRMAĞ12","MOD1"]],[0,0,0,0,0,0,0,0,["11-N","S-PROJE","EDB3"],["11-N","S-PROJE","EDB3"],0],[["9-G","TMTT9","MOD1/MOD2"],["9-G","TMTT9","MOD1/MOD2"],["9-G","TMTT9","MOD1/MOD2"],["10-G","MODTS10","SNF1"],["10-G","MODTS10","SNF1"],["10-G","GKTÜA10","SNF1"],["10-G","GKTÜA10","SNF1"],0,0,0,0],[["10-G","GKTÜA10","MOD1/MOD2"],["10-G","GKTÜA10","MOD1/MOD2"],["10-G","GKTÜA10","MOD1/MOD2"],["10-G","GKTÜA10","MOD1/MOD2"],["10-G","GKTÜA10","MOD1/MOD2"],["10-G","GKTÜA10","MOD1/MOD2"],["10-G","GKTÜA10","MOD1/MOD2"],["10-G","GKTÜA10","MOD1/MOD2"],["10-G","GKTÜA10","MOD1/MOD2"],0,0],["İBE","İBE","İBE","İBE","İBE","İBE","İBE","İBE",0,0,0]]},{"n":"SERAP TURAN","d":[[1,"Sabah","ZEMİN KAT SAĞ"]],"s":[[["9-G","TMTT9","MOD1/MOD2"],["9-G","TMTT9","MOD1/MOD2"],["9-G","TMTT9","MOD1/MOD2"],["9-G","TMTT9","MOD1/MOD2"],["12-CG MTT","S-DRA12","MOD1"],["12-CG MTT","S-DRA12","MOD1"],["12-CG MTT","S-DRA12","MOD1"],["12-CG MTT","S-DRA12","MOD1"],["12-CG MTT","S-DRA12","MOD1"],0,0],[["12-E","S-PROJE","EDB2"],["12-E","S-PROJE","EDB2"],0,0,0,0,0,0,0,0,0],[["9-G","TMTT9","MOD1/MOD2"],["9-G","TMTT9","MOD1/MOD2"],["9-G","TMTT9","MOD1/MOD2"],["10-G","MODTS10","SNF1"],["10-G","MODTS10","SNF1"],["10-G","GKTÜA10","SNF1"],["10-G","GKTÜA10","SNF1"],0,["10-G","REH","SNF2"],0,0],[["10-G","GKTÜA10","MOD1/MOD2"],["10-G","GKTÜA10","MOD1/MOD2"],["10-G","GKTÜA10","MOD1/MOD2"],["10-G","GKTÜA10","MOD1/MOD2"],["10-G","GKTÜA10","MOD1/MOD2"],["10-G","GKTÜA10","MOD1/MOD2"],["10-G","GKTÜA10","MOD1/MOD2"],["10-G","GKTÜA10","MOD1/MOD2"],["10-G","GKTÜA10","MOD1/MOD2"],0,0],[0,0,0,0,0,0,0,0,0,0,0]]},{"n":"UĞUR COŞKUN","d":[[2,"Sabah","ZEMİN KAT SOL"]],"s":[[0,0,["11-MESEM","M-AÇBF11","YİHZ"],["11-MESEM","M-AÇBF11","YİHZ"],["11-MESEM","M-MTUY11","YİHZ"],["11-MESEM","M-MTUY11","YİHZ"],["11-MESEM","M-MTUY11","YİHZ"],["11-MESEM","M-MTUY11","YİHZ"],["11-MESEM","M-MTUY11","YİHZ"],0,0],["SFLK","SFLK","SFLK","SFLK","SFLK","SFLK","SFLK","SFLK","SFLK","SFLK",0],[0,["10-E","SERAT10","YİH3A"],["10-E","SERAT10","YİH3A"],["10-E","SERAT10","YİH3A"],["10-E","SERAT10","YİH3A"],0,0,0,0,0,0],[["11-E","SERAT11","YİH3A"],["11-E","SERAT11","YİH3A"],["11-E","SERAT11","YİH3A"],["11-E","SERAT11","YİH3A"],["11-E","SERAT11","YİH3A"],["11-E","SERAT11","YİH3A"],0,["9-D","MGA9","YİH2A/YİH3A"],["9-D","MGA9","YİH2A/YİH3A"],0,0],[["11-E","S-YÖRLEZ11","YİH2A/YİH3A"],["11-E","S-YÖRLEZ11","YİH2A/YİH3A"],["11-E","S-YÖRLEZ11","YİH2A/YİH3A"],["11-E","S-YÖRLEZ11","YİH2A/YİH3A"],["11-E","S-YÖRLEZ11","YİH2A/YİH3A"],["11-E","S-YÖRLEZ11","YİH2A/YİH3A"],["11-E","S-YÖRLEZ11","YİH2A/YİH3A"],["11-E","S-YÖRLEZ11","YİH2A/YİH3A"],0,0,0]]},{"n":"HASAN BEŞİKTEPE","d":[[3,"Sabah","3. KAT SOL"]],"s":[[0,0,0,0,0,0,0,0,0,0,0],[["10-E","AŞAT10","YİH2A/YİH3A"],["10-E","AŞAT10","YİH2A/YİH3A"],["10-E","AŞAT10","YİH2A/YİH3A"],["10-E","AŞAT10","YİH2A/YİH3A"],["10-E","AŞAT10","YİH2A/YİH3A"],["9-E","TMSB9","YİH1A/YİH2A/YİH3A"],["9-E","TMSB9","YİH1A/YİH2A/YİH3A"],["9-E","TMSB9","YİH1A/YİH2A/YİH3A"],["9-E","TMSB9","YİH1A/YİH2A/YİH3A"],["9-E","TMSB9","YİH1A/YİH2A/YİH3A"],0],[["12-E","PASORG12","KİM/YİH1A"],["12-E","PASORG12","KİM/YİH1A"],["9-D","BİH9","SNF2"],["9-D","BİH9","SNF2"],["11-E","MHY11","FEL/SNF2"],["11-E","MHY11","FEL/SNF2"],"SFLK","İBE","İBE","İBE","İBE"],["SFLK",["10-E","AŞAT10","SNF1/SNF2"],"SFLK","SFLK","SFLK",["9-E","MGA9","SNF1/SNF2"],["9-E","MGA9","SNF1/SNF2"],["9-E","TMSB9","SNF1/SNF2/TAR2"],"SFLK",0,0],[["12-E","PYT12","YİH1A"],["12-E","PYT12","YİH1A"],["12-E","PYT12","YİH1A"],["12-E","PYT12","YİH1A"],["12-E","PYT12","YİH1A"],["12-E","BARİSTA12","YİH1A"],["12-E","BARİSTA12","YİH1A"],["12-E","BARİSTA12","YİH1A"],0,0,0]]},{"n":"BURAK BEKTAŞ","d":[[1,"Sabah","BODRUM KAT"]],"s":[[["11-E","AŞAT11","YİH1A/YİH2A"],["11-E","AŞAT11","YİH1A/YİH2A"],["11-E","AŞAT11","YİH1A/YİH2A"],["11-E","AŞAT11","YİH1A/YİH2A"],["11-E","AŞAT11","YİH1A/YİH2A"],["11-E","AŞAT11","YİH1A/YİH2A"],["11-E","AŞAT11","YİH1A/YİH2A"],["11-E","AŞAT11","YİH1A/YİH2A"],["11-E","AŞAT11","YİH1A/YİH2A"],0,0],["SFLK","SFLK","SFLK","SFLK","SFLK",["9-E","TMSB9","YİH1A/YİH2A/YİH3A"],["9-E","TMSB9","YİH1A/YİH2A/YİH3A"],["9-E","TMSB9","YİH1A/YİH2A/YİH3A"],["9-E","TMSB9","YİH1A/YİH2A/YİH3A"],["9-E","TMSB9","YİH1A/YİH2A/YİH3A"],0],[["9-E","BİH9","SNF1"],["9-E","BİH9","SNF1"],["9-D","BİH9","SNF2"],["9-D","BİH9","SNF2"],"SFLK",["10-D","SERAT10","YİH3A"],["10-D","SERAT10","YİH3A"],["10-D","SERAT10","YİH3A"],["10-D","SERAT10","YİH3A"],0,0],[["12-E","TMK12","YİH1A/YİH2A"],["12-E","TMK12","YİH1A/YİH2A"],["12-E","TMK12","YİH1A/YİH2A"],["12-E","TMK12","YİH1A/YİH2A"],["12-E","TMK12","YİH1A/YİH2A"],["12-E","TMK12","YİH1A/YİH2A"],["12-E","TMK12","YİH1A/YİH2A"],["9-E","TMSB9","SNF1/SNF2/TAR2"],0,0,0],["İBE","İBE","İBE","İBE",0,0,0,0,0,0,0]]},{"n":"SİNEM EKER COŞKUN","d":[[3,"Sabah","BODRUM KAT"]],"s":[[0,0,0,0,0,0,0,0,0,0,0],[["10-D","AŞAT10","YİH1A/YİH3B"],["10-D","AŞAT10","YİH1A/YİH3B"],["10-D","AŞAT10","YİH1A/YİH3B"],["10-D","AŞAT10","YİH1A/YİH3B"],["10-D","AŞAT10","YİH1A/YİH3B"],["9-D","TMSB9","YİH1B/YİH2B/YİH3B"],["9-D","TMSB9","YİH1B/YİH2B/YİH3B"],["9-D","TMSB9","YİH1B/YİH2B/YİH3B"],["9-D","TMSB9","YİH1B/YİH2B/YİH3B"],["9-D","TMSB9","YİH1B/YİH2B/YİH3B"],0],[["9-D","TMSB9","SNF2/YİH2A/YİH3A"],"SFLK",["12-E","S-SOKLEZ12","YİH1A/YİH2A"],["12-E","S-SOKLEZ12","YİH1A/YİH2A"],["12-E","S-SOKLEZ12","YİH1A/YİH2A"],["12-E","S-SOKLEZ12","YİH1A/YİH2A"],["12-E","S-SOKLEZ12","YİH1A/YİH2A"],["12-E","S-SOKLEZ12","YİH1A/YİH2A"],["12-E","S-SOKLEZ12","YİH1A/YİH2A"],"İBE","İBE"],["SFLK",["9-D","REH","KİM"],"SFLK","SFLK","SFLK",["9-E","MGA9","SNF1/SNF2"],["9-E","MGA9","SNF1/SNF2"],["9-D","MGA9","YİH2A/YİH3A"],["9-D","MGA9","YİH2A/YİH3A"],0,0],[["12-E","PYT12","YİH1A"],["12-E","PYT12","YİH1A"],["12-E","PYT12","YİH1A"],["12-E","PYT12","YİH1A"],["12-E","PYT12","YİH1A"],["10-D","AŞAT10","SNF1/SNF2"],"SFLK",0,0,0,0]]},{"n":"ZEYNEP KUŞ","d":[[4,"Sabah","2. KAT SAĞ"]],"s":[[0,0,0,0,0,0,0,0,0,0,0],[["10-D","AŞAT10","YİH1A/YİH3B"],["10-D","AŞAT10","YİH1A/YİH3B"],["10-D","AŞAT10","YİH1A/YİH3B"],["10-D","AŞAT10","YİH1A/YİH3B"],["10-D","AŞAT10","YİH1A/YİH3B"],["9-D","TMSB9","YİH1B/YİH2B/YİH3B"],["9-D","TMSB9","YİH1B/YİH2B/YİH3B"],["9-D","TMSB9","YİH1B/YİH2B/YİH3B"],["9-D","TMSB9","YİH1B/YİH2B/YİH3B"],["9-D","TMSB9","YİH1B/YİH2B/YİH3B"],0],[["9-D","TMSB9","SNF2/YİH2A/YİH3A"],0,["12-E","S-SOKLEZ12","YİH1A/YİH2A"],["12-E","S-SOKLEZ12","YİH1A/YİH2A"],["12-E","S-SOKLEZ12","YİH1A/YİH2A"],["12-E","S-SOKLEZ12","YİH1A/YİH2A"],["12-E","S-SOKLEZ12","YİH1A/YİH2A"],["12-E","S-SOKLEZ12","YİH1A/YİH2A"],["12-E","S-SOKLEZ12","YİH1A/YİH2A"],0,0],[["12-E","TMK12","YİH1A/YİH2A"],["12-E","TMK12","YİH1A/YİH2A"],["12-E","TMK12","YİH1A/YİH2A"],["12-E","TMK12","YİH1A/YİH2A"],["12-E","TMK12","YİH1A/YİH2A"],["12-E","TMK12","YİH1A/YİH2A"],["12-E","TMK12","YİH1A/YİH2A"],["9-D","MGA9","YİH2A/YİH3A"],["9-D","MGA9","YİH2A/YİH3A"],0,0],["SFLK","SFLK","SFLK","SFLK","SFLK",["10-D","AŞAT10","SNF1/SNF2"],"SFLK",0,0,0,"İBE"]]},{"n":"ELİF ASAL","d":[[2,"Sabah","BODRUM KAT"]],"s":[[["12-E","İLSERTEK12","YİH3A"],["12-E","İLSERTEK12","YİH3A"],["12-E","İLSERTEK12","YİH3A"],["12-E","İLSERTEK12","YİH3A"],["12-E","İLSERTEK12","YİH3A"],["12-E","İLSERTEK12","YİH3A"],["12-E","İLSERTEK12","YİH3A"],0,0,0,0],[["12-MESEM","M-TYT12","YİHÜ"],["12-MESEM","M-TYT12","YİHÜ"],0,0,0,["9-D","TMSB9","YİH1B/YİH2B/YİH3B"],["9-D","TMSB9","YİH1B/YİH2B/YİH3B"],["9-D","TMSB9","YİH1B/YİH2B/YİH3B"],["9-D","TMSB9","YİH1B/YİH2B/YİH3B"],["9-D","TMSB9","YİH1B/YİH2B/YİH3B"],0],[["9-D","TMSB9","SNF2/YİH2A/YİH3A"],["10-E","SERAT10","YİH3A"],["10-E","SERAT10","YİH3A"],["10-E","SERAT10","YİH3A"],["10-E","SERAT10","YİH3A"],0,["11-E","REH","TAR2"],0,0,0,0],["İBE","İBE","İBE","İBE","İBE","İBE","İBE","İBE",0,0,0],[["11-E","S-YÖRLEZ11","YİH2A/YİH3A"],["11-E","S-YÖRLEZ11","YİH2A/YİH3A"],["11-E","S-YÖRLEZ11","YİH2A/YİH3A"],["11-E","S-YÖRLEZ11","YİH2A/YİH3A"],["11-E","S-YÖRLEZ11","YİH2A/YİH3A"],["11-E","S-YÖRLEZ11","YİH2A/YİH3A"],["11-E","S-YÖRLEZ11","YİH2A/YİH3A"],["11-E","S-YÖRLEZ11","YİH2A/YİH3A"],0,"İBE","İBE"]]},{"n":"KADER ÇAKAR","d":[[3,"Sabah","1. KAT SAĞ"]],"s":[[["11-E","AŞAT11","YİH1A/YİH2A"],["11-E","AŞAT11","YİH1A/YİH2A"],["11-E","AŞAT11","YİH1A/YİH2A"],["11-E","AŞAT11","YİH1A/YİH2A"],["11-E","AŞAT11","YİH1A/YİH2A"],["11-E","AŞAT11","YİH1A/YİH2A"],["11-E","AŞAT11","YİH1A/YİH2A"],["11-E","AŞAT11","YİH1A/YİH2A"],["11-E","AŞAT11","YİH1A/YİH2A"],0,0],[["10-E","AŞAT10","YİH2A/YİH3A"],["10-E","AŞAT10","YİH2A/YİH3A"],["10-E","AŞAT10","YİH2A/YİH3A"],["10-E","AŞAT10","YİH2A/YİH3A"],["10-E","AŞAT10","YİH2A/YİH3A"],["9-E","TMSB9","YİH1A/YİH2A/YİH3A"],["9-E","TMSB9","YİH1A/YİH2A/YİH3A"],["9-E","TMSB9","YİH1A/YİH2A/YİH3A"],["9-E","TMSB9","YİH1A/YİH2A/YİH3A"],["9-E","TMSB9","YİH1A/YİH2A/YİH3A"],0],[["12-E","PASORG12","KİM/YİH1A"],["12-E","PASORG12","KİM/YİH1A"],["9-D","BİH9","SNF2"],["9-D","BİH9","SNF2"],["11-E","MHY11","FEL/SNF2"],["11-E","MHY11","FEL/SNF2"],"İBE","İBE",0,0,0],[0,["10-E","AŞAT10","SNF1/SNF2"],0,0,0,["9-E","MGA9","SNF1/SNF2"],["9-E","MGA9","SNF1/SNF2"],["9-E","TMSB9","SNF1/SNF2/TAR2"],0,0,0],["İBE","İBE","İBE","İBE","İBE","İBE","İBE","İBE",0,0,0]]},{"n":"MUSA AKDOĞAN","d":[[4,"Sabah","BODRUM KAT"]],"s":[[["12-E","İLSERTEK12","YİH3A"],["12-E","İLSERTEK12","YİH3A"],["12-E","İLSERTEK12","YİH3A"],["12-E","İLSERTEK12","YİH3A"],["12-E","İLSERTEK12","YİH3A"],["12-E","İLSERTEK12","YİH3A"],["12-E","İLSERTEK12","YİH3A"],0,["9-MESEM","M-BİH9","SNF2"],["9-MESEM","M-BİH9","SNF2"],0],[["10-MESEM","M-TYÜ10","YİHZ"],["10-MESEM","M-TYÜ10","YİHZ"],["10-MESEM","M-TYÜ10","YİHZ"],["10-MESEM","M-SER10","YİHZ"],0,["12-MESEM","M-HAMUR12","YİHZ"],["12-MESEM","M-HAMUR12","YİHZ"],["12-MESEM","M-TMY12","YİHZ"],["12-MESEM","M-TMY12","YİHZ"],["12-MESEM","M-TMY12","YİHZ"],0],[["9-E","BİH9","SNF1"],["9-E","BİH9","SNF1"],0,0,0,["10-D","SERAT10","YİH3A"],["10-D","SERAT10","YİH3A"],["10-D","SERAT10","YİH3A"],["10-D","SERAT10","YİH3A"],0,0],["İBE","İBE","İBE","İBE","İBE","İBE","İBE","İBE",0,0,0],[0,0,0,0,["9-E","REH","SNF1"],["12-E","BARİSTA12","YİH1A"],["12-E","BARİSTA12","YİH1A"],["12-E","BARİSTA12","YİH1A"],0,"İBE","İBE"]]}]};
const $=id=>document.getElementById(id),esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const TM=DATA.times;let TS=[],by={};
const DN=['Pazartesi','Salı','Çarşamba','Perşembe','Cuma'];
let ST={days:{},ibe:false};try{ST=JSON.parse(localStorage.getItem('ogr-nobet-v1'))||ST}catch(e){}
const save=()=>{try{localStorage.setItem('ogr-nobet-v1',JSON.stringify(ST))}catch(e){}};
if(!Array.isArray(ST.T))ST.T=JSON.parse(JSON.stringify(DATA.T));
function reindex(){TS=ST.T;by={};TS.forEach(t=>by[t.n]=t)}reindex();
const iso=d=>d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0');
let date=(()=>{const d=new Date();if(d.getDay()==6)d.setDate(d.getDate()+2);if(d.getDay()==0)d.setDate(d.getDate()+1);return iso(d)})();
const wd=()=>new Date(date+'T00:00:00').getDay()-1;
const D=()=>{const d=ST.days[date]||(ST.days[date]={abs:[],asg:{},ex:[],rm:[],cp:[],tc:{},lk:[]});if(!Array.isArray(d.cp))d.cp=[];if(!d.tc||typeof d.tc!=='object')d.tc={};if(!Array.isArray(d.lk))d.lk=[];return d};
const trk=s=>s.toLocaleUpperCase('tr');
function pool(w){const d=D();const n=TS.filter(t=>t.d.some(x=>x[0]==w)).map(t=>t.n);d.ex.forEach(x=>{if(!n.includes(x))n.push(x)});return n.filter(x=>!d.rm.includes(x))}
const absAt=(n,p)=>D().abs.some(a=>a.n==n&&p>=a.f-1&&p<=a.t-1);
const isClosed=(n,p)=>{const d=D();return d.cp.includes(p)||(Array.isArray(d.tc[n])&&d.tc[n].includes(p))};
const avail=(n,p,w)=>{const c=by[n].s[w][p];return (c===0||(typeof c=='string'&&ST.ibe))&&!absAt(n,p)&&!isClosed(n,p)};
function needs(w){const o=[];D().abs.forEach(a=>{for(let p=a.f-1;p<=a.t-1;p++){const c=by[a.n].s[w][p];if(Array.isArray(c))o.push({n:a.n,p,c,k:a.n+'|'+p})}});return o.sort((a,b)=>a.p-b.p||a.n.localeCompare(b.n,'tr'))}

// Eşit dağıtım algoritması (Min-Cost Max-Flow):
// 1. Mevcut geçerli atamalar korunur (redo=true ise sıfırlanır).
// 2. Kalan tüm dersler, atanabilecek maksimum ders sayısına ulaşacak ve
//    nöbetçi öğretmenler arasındaki görev yükü farkını (kareler toplamını) minimize edecek şekilde dağıtılır.
function assign(redo){
 const w=wd(),d=D(),nd=needs(w),pl=pool(w);
 if(redo){
  // Kilitli saatlerin atamalarını koru, diğerlerini temizle
  Object.keys(d.asg).forEach(k=>{
   const p=+k.split('|')[1];
   if(!d.lk.includes(p)) delete d.asg[k];
  });
 }
 const keys=new Set(nd.map(x=>x.k));
 Object.keys(d.asg).forEach(k=>{if(!keys.has(k))delete d.asg[k]});
 const load={},used={};
 pl.forEach(n=>load[n]=0);
 const use=(n,p)=>{load[n]=(load[n]||0)+1;(used[p]=used[p]||new Set()).add(n)};
 nd.forEach(x=>{
  const n=d.asg[x.k];
  if(n===undefined||n==='')return;
  if(avail(n,x.p,w)&&!(used[x.p]&&used[x.p].has(n)))use(n,x.p);
  else delete d.asg[x.k];
 });

 // Kilitli saatlere yeni atama yapılmaz (mevcut hali korunur)
 const un=nd.filter(x=>d.asg[x.k]===undefined && !d.lk.includes(x.p));
 if(!un.length||!pl.length){save();return}

 // Akış ağı kurulumu: S(0) -> Ders(i) -> (Öğretmen, Saat) -> Öğretmen(t) -> T(1)
 const S=0,T=1,adj=[[],[]];
 const newNode=()=>adj.push([])-1;
 const addEdge=(u,v,cap,cost)=>{
  const a={to:v,rev:adj[v].length,cap,cost,flow:0};
  const b={to:u,rev:adj[u].length,cap:0,cost:-cost,flow:0};
  adj[u].push(a);adj[v].push(b);
  return a;
 };

 const lNodes=un.map(()=>newNode());
 const tNodes=pl.map(()=>newNode());
 const tpMap=new Map(),tPeriodCnt=pl.map(()=>0);
 const lEdges=un.map(()=>[]);

 un.forEach((x,i)=>{
  addEdge(S,lNodes[i],1,0);
  pl.forEach((n,ti)=>{
   if(avail(n,x.p,w)&&!(used[x.p]&&used[x.p].has(n))){
    const key=ti+'|'+x.p;
    let tp=tpMap.get(key);
    if(tp===undefined){
     tp=newNode();
     tpMap.set(key,tp);
     addEdge(tp,tNodes[ti],1,0);
     tPeriodCnt[ti]++;
    }
    const e=addEdge(lNodes[i],tp,1,0);
    lEdges[i].push({ti,e});
   }
  });
 });

 // Eşit dağılım için konveks maliyet: (2*k + 1) * W -> toplam yük karelerini minimize eder
 const W=100000;
 pl.forEach((n,ti)=>{
  const base=load[n]||0;
  const own=by[n].s[w].filter(Array.isArray).length;
  const tie=own*100+ti;
  for(let m=0;m<tPeriodCnt[ti];m++){
   const k=base+m;
   addEdge(tNodes[ti],T,1,(2*k+1)*W+tie);
  }
 });

 // SPFA ile en düşük maliyetli artırıcı yollar
 const N=adj.length,INF=1e15;
 while(true){
  const dist=new Array(N).fill(INF),pv=new Array(N).fill(-1),pe=new Array(N).fill(null),inq=new Array(N).fill(false);
  dist[S]=0;inq[S]=true;
  const q=[S];
  for(let head=0;head<q.length;head++){
   const u=q[head];inq[u]=false;
   const edges=adj[u];
   for(let j=0;j<edges.length;j++){
    const e=edges[j];
    if(e.cap>e.flow&&dist[u]+e.cost<dist[e.to]){
     dist[e.to]=dist[u]+e.cost;
     pv[e.to]=u;pe[e.to]=e;
     if(!inq[e.to]){q.push(e.to);inq[e.to]=true}
    }
   }
  }
  if(dist[T]===INF)break;
  for(let v=T;v!==S;v=pv[v]){
   const e=pe[v];
   e.flow+=1;
   adj[v][e.rev].flow-=1;
  }
 }

 un.forEach((x,i)=>{
  const hit=lEdges[i].find(item=>item.e.flow===1);
  if(hit)d.asg[x.k]=pl[hit.ti];
 });
 save();
}

function find(v){v=trk(v.trim());if(!v)return null;let t=TS.find(x=>x.n==v);if(t)return t;const m=TS.filter(x=>x.n.includes(v));return m.length==1?m[0]:null}
function addAbs(){const i=$('ai'),t=find(i.value);if(!t){$('msg').textContent='Öğretmen bulunamadı; listeden seçin ya da adını tam yazın.';return}
 const d=D();if(d.abs.some(a=>a.n==t.n)){$('msg').textContent=t.n+' zaten ekli.';return}
 d.abs.push({n:t.n,f:1,t:11});i.value='';$('msg').textContent='';assign(false);render()}
function delAbs(n){const d=D();d.abs=d.abs.filter(a=>a.n!=n);assign(false);render()}
function setR(n,k,v){const a=D().abs.find(x=>x.n==n);a[k]=+v;if(a.f>a.t){if(k=='f')a.t=a.f;else a.f=a.t}Object.keys(D().asg).forEach(x=>{if(x.startsWith(n+'|'))delete D().asg[x]});assign(false);render()}
function addEx(){const i=$('xi'),t=find(i.value);if(!t)return;const d=D();d.rm=d.rm.filter(x=>x!=t.n);if(!pool(wd()).includes(t.n))d.ex.push(t.n);i.value='';assign(false);render()}
function rmDuty(n){const d=D();if(d.ex.includes(n))d.ex=d.ex.filter(x=>x!=n);else d.rm.push(n);Object.keys(d.asg).forEach(k=>{if(d.asg[k]==n)delete d.asg[k]});assign(false);render()}
function undo(n){const d=D();d.rm=d.rm.filter(x=>x!=n);assign(false);render()}
function setA(k,v){D().asg[k]=v;save();render()}

function tgGlobalP(p){
 const d=D();
 if(d.cp.includes(p))d.cp=d.cp.filter(x=>x!=p);
 else d.cp.push(p);
 $('msg').textContent='';
 assign(false);render();
}
function tgLock(p){
 const d=D();
 if(d.lk.includes(p)) d.lk=d.lk.filter(x=>x!=p);
 else d.lk.push(p);
 save();render();
}
function tgCell(n,p){
 const d=D(),w=wd();
 if(d.cp.includes(p)){
  $('msg').textContent=(p+1)+'. ders saati tüm nöbetçiler için kapalı. Açmak için üstteki saat düğmesine tıklayın.';
  return;
 }
 if(d.lk.includes(p)){
  $('msg').textContent=(p+1)+'. ders saati kilitli. Değiştirmek için önce üstteki kilit düğmesinden kilidi açın.';
  return;
 }
 const nd=needs(w),asgItem=nd.find(x=>d.asg[x.k]==n&&x.p==p);
 const arr=d.tc[n]||(d.tc[n]=[]);
 if(asgItem){
  delete d.asg[asgItem.k];
  if(!arr.includes(p))arr.push(p);
  assign(false);render();return;
 }
 if(arr.includes(p)){
  d.tc[n]=arr.filter(x=>x!=p);
  if(!d.tc[n].length)delete d.tc[n];
  assign(false);render();return;
 }
 const c=by[n].s[w][p];
 if((c===0||(typeof c=='string'&&ST.ibe))&&!absAt(n,p)){
  arr.push(p);
  save();render();
 }
}

function shortN(n){const p=n.trim().split(/\s+/);return p.length>1?p[0][0]+'. '+p.slice(1).join(' '):n}

function render(){
 $('dt').value=date;$('ib').checked=!!ST.ibe;const w=wd(),ok=w>=0&&w<=4;
 $('wk').hidden=ok;$('main').hidden=!ok;if(!ok)return;
 const d=D();
 $('ph').innerHTML='<b>Nöbetçi Öğretmen Ders Görevlendirme Şablonu</b> · '+date.split('-').reverse().join('.')+' '+DN[w];
 $('abs').innerHTML=d.abs.map(a=>{const o=v=>Array.from({length:11},(_,i)=>`<option value="${i+1}"${i+1==v?' selected':''}>${i+1}</option>`).join('');
  return `<div class="chip">${esc(a.n)} <select aria-label="Başlangıç saati" data-n="${esc(a.n)}" onchange="setR(this.dataset.n,'f',this.value)">${o(a.f)}</select>–<select aria-label="Bitiş saati" data-n="${esc(a.n)}" onchange="setR(this.dataset.n,'t',this.value)">${o(a.t)}</select>. ders<button class="x" aria-label="${esc(a.n)} kaldır" data-n="${esc(a.n)}" onclick="delAbs(this.dataset.n)">×</button></div>`}).join('');
 const pl=pool(w),nd=needs(w),used={},cnt={};
 nd.forEach(x=>{const n=d.asg[x.k];if(n){(used[x.p]=used[x.p]||new Set()).add(n);cnt[n]=(cnt[n]||0)+1}});

 // Global saat kapatma + kilitleme çubuğu
 $('pbar').innerHTML='<b>Saat kapat (tüm nöbetçiler):</b>'+TM.map((_,p)=>{
  const off=d.cp.includes(p);
  return `<button type="button" class="pbtn${off?' off':''}" aria-pressed="${off}" title="${p+1}. ders saatini ${off?'aç':'kapat'}" onclick="tgGlobalP(${p})">${p+1}</button>`;
 }).join('')+(d.cp.length?` <button type="button" class="s" style="padding:3px 9px;font-size:12px" onclick="D().cp=[];assign(false);render()">Tümünü aç</button>`:'')
 +'<span style="margin:0 8px;color:var(--line)">|</span><b>Saat kilitle (yeniden dağıtımda koru):</b>'+TM.map((_,p)=>{
  const lk=d.lk.includes(p);
  return `<button type="button" class="pbtn${lk?' on':''}" style="${lk?'background:var(--acc);color:var(--onacc);border-color:var(--acc)':''}" aria-pressed="${lk}" title="${p+1}. ders saatini ${lk?'kilidi aç':'kilitle'} — kilitliyken Baştan dağıt bu saati değiştirmez" onclick="tgLock(${p})">${p+1}</button>`;
 }).join('')+(d.lk.length?` <button type="button" class="s" style="padding:3px 9px;font-size:12px" onclick="D().lk=[];save();render()">Tüm kilitleri aç</button>`:'');

 // PDF Şablon Tablosu
 $('ds').textContent=`${DN[w]} · ${pl.length} öğretmen`;
 const cols='<colgroup><col class="c-idx"><col class="c-name">'+TM.map(()=>'<col>').join('')+'<col class="c-act noprint"></colgroup>';
 const hdr=`<thead><tr><th colspan="2" rowspan="2">Öğretmen</th><th colspan="11" class="day-hdr">${esc(DN[w])} <span class="noprint" style="font-weight:400;font-size:12px;color:var(--mut)">(${date.split('-').reverse().join('.')})</span></th><th rowspan="2" class="noprint"></th></tr><tr>${TM.map((t,p)=>`<th class="p-hdr${d.cp.includes(p)?' off':''}${d.lk.includes(p)?' locked':''}">(${p+1})${d.lk.includes(p)?' 🔒':''}<span>${t[0]}</span><span>${t[1]}</span></th>`).join('')}</tr></thead>`;
 const tbody=pl.length?pl.map((n,i)=>{
  const info=by[n];
  const tags=[cnt[n]?cnt[n]+' görev':'',d.ex.includes(n)?'ek nöbetçi':'',d.abs.some(a=>a.n==n)?'gelmedi':''].filter(Boolean).join(' · ');
  const cells=TM.map((_,p)=>{
   const c=info.s[w][p],gOff=d.cp.includes(p),tOff=Array.isArray(d.tc[n])&&d.tc[n].includes(p),off=gOff||tOff;
   const asg=nd.find(x=>d.asg[x.k]==n&&x.p==p);
   if(asg){
    const isLk=d.lk.includes(p);
    return `<td class="cell asg" title="Atanan ders: ${esc(asg.c[0])} · ${esc(asg.c[1])}${asg.c[2]?' · Yer: '+esc(asg.c[2]):''}${isLk?' — KİLİTLİ':''}"><button type="button" class="cell-x noprint" title="Görevi kaldır ve bu saati kapat" data-n="${esc(n)}" data-p="${p}" onclick="tgCell(this.dataset.n,+this.dataset.p)">×</button><div class="c-cls">${esc(asg.c[0])}${isLk?' 🔒':''}</div><div class="c-sub">${esc(asg.c[1])}</div>${asg.c[2]?`<div class="c-sub">${esc(asg.c[2])}</div>`:''}</td>`;
   }
   if(Array.isArray(c)){
    const ab=absAt(n,p);
    return `<td class="cell${ab?' abs':''}"><div class="c-cls">${esc(c[0])}</div><div class="c-sub">${esc(c[1])}</div>${ab?'<div class="c-abs-lbl">GELMEDİ</div>':''}</td>`;
   }
   if(absAt(n,p)){
    return `<td class="cell abs"><div class="c-abs-lbl">GELMEDİ</div></td>`;
   }
   if(off){
    return `<td class="cell closed${gOff?' gclosed':''}" data-n="${esc(n)}" data-p="${p}" title="${gOff?'Tüm nöbetçiler için kapalı':'Açmak için tıklayın'}" onclick="tgCell(this.dataset.n,+this.dataset.p)">KAPALI</td>`;
   }
   if(typeof c==='string'){
    return `<td class="cell ibe${ST.ibe?' open':''}" ${ST.ibe?`data-n="${esc(n)}" data-p="${p}" title="Boş sayılıyor — kapatmak için tıklayın" onclick="tgCell(this.dataset.n,+this.dataset.p)"`:''}>${esc(c)}</td>`;
   }
   return `<td class="cell free" data-n="${esc(n)}" data-p="${p}" title="Bu saati kapatmak için tıklayın" onclick="tgCell(this.dataset.n,+this.dataset.p)"></td>`;
  }).join('');
  return `<tr><td class="idx">${i+1}</td><td class="tname">${esc(n)}${tags?`<small>${esc(tags)}</small>`:''}</td>${cells}<td class="noprint"><button class="x" aria-label="${esc(n)} nöbetten çıkar" data-n="${esc(n)}" onclick="rmDuty(this.dataset.n)">×</button></td></tr>`;
 }).join(''):`<tr><td colspan="14" style="padding:14px">Bu gün için kayıtlı nöbetçi öğretmen yok.</td></tr>`;
 $('tpl').innerHTML=cols+hdr+'<tbody>'+tbody+'</tbody>';

 const nonDuty=nd.filter(x=>d.asg[x.k]&&!pl.includes(d.asg[x.k]));
 if(nonDuty.length){
  $('extn').hidden=false;
  $('extn').textContent='Nöbetçi listesi dışından atananlar: '+nonDuty.map(x=>`${x.p+1}. ders ${x.c[0]} (${x.c[1]}) → ${d.asg[x.k]}`).join(' · ');
 }else $('extn').hidden=true;

 let miss=0;
 const rows=nd.map(x=>{const cur=d.asg[x.k]||'';if(!cur)miss++;
  const opt=n=>`<option value="${esc(n)}"${n==cur?' selected':''}>${esc(n)}</option>`;
  const free=n=>avail(n,x.p,w)&&(n==cur||!(used[x.p]&&used[x.p].has(n)));
  const a=pl.filter(free),b=TS.map(t=>t.n).filter(n=>!pl.includes(n)&&free(n));
  const pOff=d.cp.includes(x.p), pLk=d.lk.includes(x.p);
  const dis=pOff||pLk;
  return `<tr class="${cur?'':'miss'}"><td>${x.p+1}. ders<small>${TM[x.p][0]}–${TM[x.p][1]}</small>${pOff?'<small style="color:var(--at)">Saat kapalı</small>':''}${pLk?'<small style="color:var(--acc)">🔒 Kilitli</small>':''}</td><td>${esc(x.n)}</td><td>${esc(x.c[0])}<small>${esc(x.c[1])}</small></td><td>${esc(x.c[2])}</td><td><select data-k="${esc(x.k)}" onchange="setA(this.dataset.k,this.value)"${dis?' disabled':''}><option value="">${pOff?'— Saat kapalı —':(pLk?(cur||'— Kilitli —'):'— Atanmadı —')}</option>${a.length?`<optgroup label="Nöbetçi (bu saatte boş)">${a.map(opt).join('')}</optgroup>`:''}${b.length?`<optgroup label="Diğer boş öğretmenler">${b.map(opt).join('')}</optgroup>`:''}</select></td></tr>`});
 $('tb').innerHTML=nd.length?'<tr><th>Ders saati</th><th>Gelmeyen öğretmen</th><th>Sınıf / Ders</th><th>Yer</th><th>Görevli öğretmen</th></tr>'+rows.join(''):`<tr><td>${d.abs.length?'Seçilen öğretmenlerin bu günkü saat aralığında dersi yok.':'Henüz gelmeyen öğretmen eklenmedi.'}</td></tr>`;
 $('sm').textContent=nd.length?`${nd.length} ders · ${nd.length-miss} görevlendirildi`+(miss?` · ${miss} ders karşılanamadı`:''):'';
 $('rm').innerHTML=d.rm.map(n=>`<div class="chip">${esc(n)} nöbetten çıkarıldı<button class="s" data-n="${esc(n)}" onclick="undo(this.dataset.n)">Geri al</button></div>`).join('');
}

function copyText(t,okMsg){
 const m=$('msg'),ok=()=>m.textContent=okMsg;
 const fb=()=>{const e=document.createElement('textarea');e.value=t;document.body.appendChild(e);e.select();try{document.execCommand('copy');ok()}catch(x){m.textContent='Kopyalanamadı.'}e.remove()};
 try{navigator.clipboard.writeText(t).then(ok,fb)}catch(e){fb()}
}
function cp(){const w=wd(),d=D(),r=['Ders\tSaat\tGelmeyen öğretmen\tSınıf\tDers\tYer\tGörevli öğretmen'];
 needs(w).forEach(x=>r.push([x.p+1,TM[x.p][0]+'-'+TM[x.p][1],x.n,x.c[0],x.c[1],x.c[2],d.asg[x.k]||'ATANMADI'].join('\t')));
 copyText(r.join('\n'),'Görev listesi kopyalandı. Excel’de bir hücreye yapıştırabilirsiniz.');
}
function cpTpl(){
 const w=wd(),d=D(),pl=pool(w),nd=needs(w);
 const r=[['#','Öğretmen',...TM.map((t,p)=>`(${p+1}) ${t[0]}-${t[1]}`)].join('\t')];
 pl.forEach((n,i)=>{
  const row=[i+1,n];
  TM.forEach((_,p)=>{
   const c=by[n].s[w][p],asg=nd.find(x=>d.asg[x.k]==n&&x.p==p);
   if(asg)row.push(`${asg.c[0]} ${asg.c[1]} (Nöbet: ${shortN(asg.n)})`);
   else if(Array.isArray(c))row.push(`${c[0]} ${c[1]}`);
   else if(absAt(n,p))row.push('GELMEDİ');
   else if(isClosed(n,p))row.push('KAPALI');
   else if(typeof c==='string')row.push(c);
   else row.push('');
  });
  r.push(row.join('\t'));
 });
 copyText(r.join('\n'),'Dağıtım şablonu kopyalandı. Excel’de bir hücreye yapıştırabilirsiniz.');
}
function printTpl(){
 document.body.classList.add('print-tpl');
 const clr=()=>{document.body.classList.remove('print-tpl');window.removeEventListener('afterprint',clr)};
 window.addEventListener('afterprint',clr);
 try{window.print()}catch(e){}
 setTimeout(clr,1500);
}

function jpegTpl(){
 const msg=$('msg');
 try{
  const w=wd();
  if(!(w>=0&&w<=4)){msg.textContent='Hafta sonu için şablon yok; hafta içi bir tarih seçin.';return}
  const tbl=$('tpl');
  const hr=tbl.tHead.rows[1].cells, rows=[...tbl.tBodies[0].rows];
  const S=2, FONT='Figtree,system-ui,"Segoe UI",Arial,sans-serif';
  const M=20, idxW=30, nameW=170, colW=84, nP=hr.length;
  const W=M*2+idxW+nameW+colW*nP, titleH=64, h1=28, h2=50, rowH=52, legH=34;
  const H=titleH+h1+h2+rowH*Math.max(rows.length,1)+legH+M;
  const cv=document.createElement('canvas');cv.width=W*S;cv.height=H*S;
  const g=cv.getContext('2d');g.scale(S,S);
  const INK='#16222E',MUT='#5B6B7A',LINE='#6B7785',HEAD='#F3F5F7';
  g.fillStyle='#fff';g.fillRect(0,0,W,H);
  g.textBaseline='middle';
  const txt=(t,x,y,size,wt,col,al,maxW)=>{
   let sz=size;g.font=`${wt} ${sz}px ${FONT}`;
   while(maxW&&g.measureText(t).width>maxW&&sz>7){sz-=.5;g.font=`${wt} ${sz}px ${FONT}`}
   g.fillStyle=col;g.textAlign=al;g.fillText(t,x,y);
  };
  const box=(x,y,wd_,ht,fill)=>{
   g.fillStyle=fill;g.fillRect(x,y,wd_,ht);
   g.strokeStyle=LINE;g.lineWidth=1;g.strokeRect(x+.5,y+.5,wd_-1,ht-1);
  };
  // Başlık
  txt($('ph').textContent,M,22,18,700,INK,'left',W-M*2-190);
  txt($('ds').textContent,M,46,13,400,MUT,'left');
  txt('Hazırlayan Fatih Yüksel',W-M,14,12,600,MUT,'right');
  // Üst başlık
  let x0=M,y0=titleH;
  box(x0,y0,idxW+nameW,h1+h2,HEAD);
  txt('Öğretmen',x0+(idxW+nameW)/2,y0+(h1+h2)/2,13,700,INK,'center');
  box(x0+idxW+nameW,y0,colW*nP,h1,HEAD);
  txt(DN[w]+' ('+date.split('-').reverse().join('.')+')',x0+idxW+nameW+colW*nP/2,y0+h1/2,14,700,INK,'center');
  [...hr].forEach((th,i)=>{
   const x=x0+idxW+nameW+i*colW, off=th.classList.contains('off');
   box(x,y0+h1,colW,h2,off?'#FCE8D8':HEAD);
   const sp=th.querySelectorAll('span');
   txt(th.firstChild.textContent.trim(),x+colW/2,y0+h1+14,12,700,off?'#9A3412':INK,'center',colW-6);
   if(sp[0])txt(sp[0].textContent,x+colW/2,y0+h1+29,10,400,off?'#9A3412':MUT,'center');
   if(sp[1])txt(sp[1].textContent,x+colW/2,y0+h1+41,10,400,off?'#9A3412':MUT,'center');
  });
  // Gövde
  const bodyY=titleH+h1+h2;
  if(!rows.length||rows[0].cells.length<5){
   box(M,bodyY,W-M*2,rowH,'#fff');
   txt(rows[0]?rows[0].textContent.trim():'Kayıt yok',W/2,bodyY+rowH/2,13,400,INK,'center');
  }else rows.forEach((tr,r)=>{
   const y=bodyY+r*rowH,c=tr.cells;
   box(M,y,idxW,rowH,'#fff');
   txt(c[0].textContent.trim(),M+idxW/2,y+rowH/2,12,600,MUT,'center');
   box(M+idxW,y,nameW,rowH,'#fff');
   const nm=c[1].firstChild?c[1].firstChild.textContent.trim():c[1].textContent.trim();
   txt(nm,M+idxW+8,y+rowH/2,12.5,700,INK,'left',nameW-14);
   for(let i=0;i<nP;i++){
    const td=c[2+i];if(!td)continue;
    const x=M+idxW+nameW+i*colW,cl=td.classList;
    const asg=cl.contains('asg'),abs=cl.contains('abs'),clo=cl.contains('closed');
    box(x,y,colW,rowH,asg?'#E1F1EB':abs?'#FCE8D8':clo?'#E4E9EE':'#fff');
    const L=[];
    td.querySelectorAll('div').forEach(d=>{
     const t=d.textContent.trim();if(!t)return;
     if(d.classList.contains('c-cls'))L.push([t,12.5,700,INK]);
     else if(d.classList.contains('c-sub'))L.push([t,10.5,400,asg?INK:MUT]);
     else if(d.classList.contains('c-abs-lbl'))L.push([t,10,700,'#9A3412']);
    });
    if(!L.length){
     const t=[...td.childNodes].filter(n=>n.nodeType===3).map(n=>n.textContent).join('').trim();
     if(t)L.push([t,10,700,clo?'#64748B':MUT]);
    }
    const lh=14,top=y+rowH/2-(L.length-1)*lh/2;
    L.forEach((l,k)=>txt(l[0],x+colW/2,top+k*lh,l[1],l[2],l[3],'center',colW-6));
   }
  });
  // Açıklama
  const ly=bodyY+Math.max(rows.length,1)*rowH+18;
  let lx=M;
  [['#E1F1EB','Atanan nöbet dersi'],['#E4E9EE','Kapalı saat'],['#FCE8D8','Gelmedi']].forEach(([col,t])=>{
   g.fillStyle=col;g.fillRect(lx,ly-7,14,14);g.strokeStyle=LINE;g.strokeRect(lx+.5,ly-6.5,13,13);
   txt(t,lx+20,ly,11,400,MUT,'left');lx+=20+g.measureText(t).width+22;
  });
  const name='nobet_'+date+'_'+DN[w]+'.jpg';
  cv.toBlob(async blob=>{
   if(!blob){msg.textContent='JPEG oluşturulamadı.';return}
   const file=new File([blob],name,{type:'image/jpeg'});
   try{
    if(navigator.canShare&&navigator.canShare({files:[file]})&&/Android|iPhone|iPad|iPod/i.test(navigator.userAgent)){
     await navigator.share({files:[file],title:'Nöbet dağıtım şablonu'});
     msg.textContent='JPEG hazır. Paylaşma menüsünden “Görüntüyü kaydet” veya WhatsApp gibi bir uygulama seçebilirsiniz.';
     return;
    }
   }catch(e){if(e&&e.name==='AbortError')return}
   const u=URL.createObjectURL(blob),a=document.createElement('a');
   a.href=u;a.download=name;document.body.appendChild(a);a.click();a.remove();
   setTimeout(()=>URL.revokeObjectURL(u),4000);
   msg.textContent='JPEG indirildi: '+name;
  },'image/jpeg',.92);
 }catch(e){msg.textContent='JPEG oluşturulamadı: '+e.message}
}

$('dt').addEventListener('change',e=>{if(e.target.value){date=e.target.value;if(wd()>=0&&wd()<=4)assign(false);render()}});
$('ai').addEventListener('keydown',e=>{if(e.key==='Enter')addAbs()});
$('xi').addEventListener('keydown',e=>{if(e.key==='Enter')addEx()});
if(wd()>=0&&wd()<=4)assign(false);
render();
const DS=['Pzt','Sal','Çar','Per','Cum'];
function refresh(){if(wd()>=0&&wd()<=4)assign(false);render();tmRender()}
function tmRender(){
 const q=trk($('tq').value.trim());
 const L=TS.filter(t=>!q||t.n.includes(q)).sort((a,b)=>a.n.localeCompare(b.n,'tr'));
 $('tmc').textContent=TS.length+' öğretmen';
 $('tml').innerHTML=L.map(t=>{const nl=t.s.reduce((a,x)=>a+x.filter(Array.isArray).length,0);
  return `<div class="duty tm"><div><b>${esc(t.n)}</b><small>${nl} ders saati</small></div><div class="dcs">${DS.map((x,i)=>{const on=t.d.some(y=>y[0]==i);return `<button class="dc${on?' on':''}" aria-pressed="${on}" title="${DN[i]} nöbetçi" data-n="${esc(t.n)}" data-i="${i}" onclick="tgDuty(this.dataset.n,+this.dataset.i)">${x}</button>`}).join('')}</div><button class="x" aria-label="${esc(t.n)} öğretmenini sil" data-n="${esc(t.n)}" onclick="delT(this.dataset.n)">×</button></div>`}).join('')||'<p class="hint">Eşleşen öğretmen yok.</p>';
 $('tl').innerHTML=TS.map(t=>`<option value="${esc(t.n)}">`).join('');
}
function tgDuty(n,i){const t=by[n];if(!t)return;const on=t.d.some(y=>y[0]==i);t.d=on?t.d.filter(y=>y[0]!=i):[...t.d,[i,'Sabah','']];
 if(on&&i==wd()){const d=D();Object.keys(d.asg).forEach(k=>{if(d.asg[k]==n)delete d.asg[k]})}save();refresh()}
function delT(n){const i=TS.findIndex(t=>t.n==n);if(i<0)return;ST.last={t:TS[i],i};ST.T.splice(i,1);reindex();
 Object.values(ST.days).forEach(d=>{d.abs=d.abs.filter(a=>a.n!=n);d.ex=d.ex.filter(x=>x!=n);d.rm=d.rm.filter(x=>x!=n);if(d.tc)delete d.tc[n];Object.keys(d.asg).forEach(k=>{if(d.asg[k]==n||k.startsWith(n+'|'))delete d.asg[k]})});
 save();$('tmsg').innerHTML=esc(n)+' listeden silindi. <button class="s" onclick="undoT()">Geri al</button>';refresh()}
function undoT(){const l=ST.last;if(!l||by[l.t.n])return;ST.T.splice(Math.min(l.i,ST.T.length),0,l.t);ST.last=null;reindex();save();$('tmsg').textContent=l.t.n+' geri eklendi.';refresh()}
function addT(){const i=$('tn'),n=trk(i.value.trim().replace(/\s+/g,' '));if(!n)return;if(by[n]){$('tmsg').textContent=n+' zaten listede.';return}
 ST.T.push({n,d:[],s:Array.from({length:5},()=>Array(11).fill(0))});reindex();i.value='';save();
 $('tmsg').textContent=n+' eklendi. Nöbet günlerini yandaki düğmelerden işaretleyebilirsiniz. Ders programı girilmediği için tüm saatlerde boş sayılır.';refresh()}
let rs=0;
function resetT(){const b=$('rs');if(!rs){rs=1;b.textContent='Emin misiniz? Tekrar tıklayın';return}rs=0;b.textContent='PDF’ten yüklenen listeye dön';
 ST.T=JSON.parse(JSON.stringify(DATA.T));ST.last=null;reindex();
 Object.values(ST.days).forEach(d=>{d.asg={};d.abs=d.abs.filter(a=>by[a.n]);d.ex=[];d.rm=[];d.cp=[];d.tc={}});
 save();$('tmsg').textContent='Liste PDF’teki ilk haline döndürüldü.';refresh()}
$('tn').addEventListener('keydown',e=>{if(e.key==='Enter')addT()});
tmRender();
</script>
</body>
</html>
