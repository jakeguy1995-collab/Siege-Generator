<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-wi
<title>Siege loadout randomiser</title>
<meta name="description" content="Random Rainb
<link rel="preconnect" href="https://fonts.goo
<link rel="preconnect" href="https://fonts.gst
<link href="https://fonts.googleapis.com/css2?
<style>
:root{
  --bg:#17212b; --panel:#1f2c39; --line:#33465
  --atk:#f0a63a; --def:#5aa9e6; --accent:var(-
  --head:"Barlow Condensed","Arial Narrow",Imp
  --body:"Barlow",system-ui,-apple-system,"Seg
}
body.def{--accent:var(--def)}
*{box-sizing:border-box}
html,body{margin:0}
body{background:var(--bg);color:var(--text);fo
  background-image:linear-gradient(var(--line)
  background-size:48px 48px;background-positio
body::before{content:"";position:fixed;inset:0
main{position:relative;max-width:760px;margin:
h1{font:800 clamp(34px,8vw,56px)/1 var(--head)
.sub{color:var(--muted);margin:0 0 22px}
.bar{display:flex;flex-wrap:wrap;gap:10px;alig
.seg{display:inline-flex;border:1px solid var(
.seg button{background:none;border:0;color:var
.seg button[aria-pressed=true]{background:var(
button{font-family:inherit}
:focus-visible{outline:2px solid var(--accent)
.go{flex:1 1 200px;background:var(--accent);co
.go:active{transform:translateY(1px)}
.dossier{background:var(--panel);border:1px so
.opline{display:flex;justify-content:space-bet
.side{color:var(--accent);font:600 18px var(--
.opname{font:800 clamp(52px,16vw,104px)/.92 va
.row{display:grid;grid-template-columns:1fr au
.lab{color:var(--muted);font-size:14px}
.val{font:600 28px/1.1 var(--head);letter-spac
.att{display:flex;flex-wrap:wrap;gap:6px;margi
