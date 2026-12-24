import asyncio, json, os, re
from datetime import datetime, timedelta, timezone
from telethon import TelegramClient
from google.colab import files

# ==========================================
#  TG Archive Exporter (1-Year Text Edition)
#  Created by: Prabhav (@PrabhavX0)
#  YouTube: https://www.youtube.com/@PrabhavX0
#  License: Credit required for redistribution
# ==========================================

YT = "https://www.youtube.com/@PrabhavX0"
print("⚡ TG Archive Exporter — by Prabhav (@PrabhavX0)")
print(f"📺 Please subscribe & watch my videos: {YT}\n")

API_ID = int(input("Enter your API_ID (from my.telegram.org): ").strip())
API_HASH = input("Enter your API_HASH: ").strip().strip('"')

c = TelegramClient("s", API_ID, API_HASH)
await c.start()
cut = datetime.now(timezone.utc) - timedelta(days=365)
R, U = [], set()

for d in await c.get_dialogs():
    e, un, msgs = d.entity, getattr(d.entity, "username", None), []
    tp = "Supergroup" if (d.is_channel and getattr(e, "megagroup", False)) else "Channel" if d.is_channel else "Group" if d.is_group else "Bot" if getattr(e, "bot", False) else "User"
    lk = (f"https://t.me/{un}" if un else f"https://t.me/c/{str(e.id).replace('-100','')}/1") if d.is_channel else (f"https://t.me/{un}" if un else "")
    if not (d.date and d.date < cut):
        try:
            async for m in c.iter_messages(e, limit=2000):
                if m.date and m.date < cut: break
                t = m.message or ("[Media]" if m.media else "[Service]")
                sn = "You" if m.out else (getattr(m.sender, "first_name", None) or d.name or "")
                msgs.append({"s": sn, "d": m.date.strftime("%Y-%m-%d %H:%M"), "t": t})
                U.update(re.findall(r"https?://[^\s<>\"'\)\]]+", t))
        except: pass
    R.append({"tp": tp, "n": d.name or "Deleted", "id": str(e.id), "u": f"@{un}" if un else "—", "lk": lk, "m": msgs})
await c.disconnect()

# Sort most active chats first
R.sort(key=lambda x: len(x["m"]), reverse=True)

h = f"""<!doctype html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>TG Archive — by Prabhav (@PrabhavX0)</title><script src="https://cdn.tailwindcss.com"></script></head>
<body class="bg-zinc-950 text-zinc-100 p-5 max-w-5xl mx-auto">
<div class="flex flex-wrap justify-between items-center gap-2 mb-3">
  <b class="text-lg">TG Archive <span class="text-xs font-normal text-zinc-400">by Prabhav (@PrabhavX0)</span></b>
  <a href="{YT}" target="_blank" class="text-xs px-3 py-1 rounded bg-red-600/20 border border-red-500/40 text-red-400 hover:bg-red-600/30">▶ Subscribe & Watch Videos</a>
</div>
<div class="flex flex-wrap gap-2 mb-3 items-center">
  <input id=q placeholder="Search name, ID, @user, message..." class="bg-zinc-900 border border-zinc-800 rounded px-3 py-1.5 flex-1 text-sm outline-none focus:border-blue-500">
  <div id=tb class="flex flex-wrap gap-1 text-xs"></div>
  <label class="text-xs text-zinc-400 flex items-center gap-1 cursor-pointer"><input type="checkbox" id=hi> Hide 0 msgs</label>
</div>
<div id=st class="text-xs text-zinc-400 mb-2"></div>
<div id=o class="space-y-1 text-sm"></div>
<footer class="mt-6 text-center text-xs text-zinc-400 border-t border-zinc-800 pt-4 space-y-1">
  <div>Thanks for using TG Archive Exporter! Made by <b class="text-zinc-200">Prabhav (@PrabhavX0)</b></div>
  <div>If this helped you, please <a href="{YT}" target="_blank" class="text-red-400 underline">subscribe to my YouTube channel</a> and watch my videos.</div>
</footer>
<script>
const D={json.dumps(R,ensure_ascii=False)},U={json.dumps(sorted(U))},T=['All','User','Bot','Group','Supergroup','Channel'];let cur='All';
const esc=s=>String(s??'').replace(/[&<>]/g,m=>({{'&':'&amp;','<':'&lt;','>':'&gt;'}}[m]));
const cp=(t,e)=>{{e.stopPropagation();navigator.clipboard.writeText(t);const b=e.target,o=b.textContent;b.textContent='✓';setTimeout(()=>b.textContent=o,900);}};
const fmt=(t,qv)=>{{let s=esc(t).replace(/(https?:\\/\\/[^\\s<"']+)/g,'<a href="$1" target="_blank" class="text-blue-400 underline">$1</a>');if(qv){{const re=new RegExp('('+qv.replace(/[.*+?^${{}}()|[\\]\\\\]/g,'\\\\$&')+')','gi');s=s.replace(re,'<mark class="bg-yellow-500/30 text-yellow-200 rounded px-0.5">$1</mark>');}}return s;}};
const r=()=>{{
  const qv=q.value.trim(), ql=qv.toLowerCase();
  tb.innerHTML=T.map(t=>`<button onclick="cur='${{t}}';r()" class="px-2.5 py-1 rounded border ${{cur==t?'bg-zinc-100 text-zinc-950 font-medium':'border-zinc-800 text-zinc-400'}}">${{t}}</button>`).join('');
  const F=D.filter(x=>(cur=='All'||x.tp==cur)&&(!hi.checked||x.m.length>0)&&(!ql||JSON.stringify(x).toLowerCase().includes(ql)));
  st.textContent=`Showing ${{F.length}} chats · ${{F.reduce((a,b)=>a+b.m.length,0)}} messages · ${{U.length}} unique URLs`;
  o.innerHTML=F.map(x=>`<details class="bg-zinc-900 border border-zinc-800 rounded p-2.5"><summary class="cursor-pointer flex flex-wrap justify-between gap-2"><b>${{fmt(x.n,qv)}} <span class="text-[10px] text-zinc-500 font-normal">[${{x.tp}}]</span></b><span class="text-xs font-mono text-zinc-400">${{x.id}} <button onclick="cp('${{x.id}}',event)" class="text-zinc-500 hover:text-zinc-200">⧉</button> · ${{esc(x.u)}}${{x.u!='—'?` <button onclick="cp('${{x.u}}',event)" class="text-zinc-500 hover:text-zinc-200">⧉</button>`:''}} · ${{x.m.length}} msgs${{x.lk?` <a href="${{x.lk}}" target="_blank" class="text-blue-400 ml-1" onclick="event.stopPropagation()">↗</a>`:''}}</span></summary><div class="mt-2 space-y-1 text-xs border-t border-zinc-800 pt-2">${{x.m.map(m=>`<div><span class="text-zinc-500">[${{m.d}}] ${{esc(m.s)}}:</span> <span class="whitespace-pre-wrap">${{fmt(m.t,qv)}}</span></div>`).join('')||'<span class="text-zinc-500">No messages in the last 1 year.</span>'}}</div></details>`).join('')+(U.length?`<details class="bg-zinc-900 border border-zinc-800 rounded p-2.5 mt-3"><summary class="cursor-pointer font-bold">URLs (${{U.length}})</summary><div class="mt-2 text-xs break-all">${{U.map(u=>`<a href="${{esc(u)}}" target="_blank" class="block text-blue-400">${{fmt(u,qv)}}</a>`).join('')}}</div></details>`:'');
}};
q.oninput=r;hi.onchange=r;r();</script></body></html>"""

open("tg.html", "w", encoding="utf-8").write(h)
files.download("tg.html")
if os.path.exists("s.session"): os.remove("s.session")

print("\n✅ Done! tg.html downloaded & session cleaned up.")
print(f"🙏 Thanks for using! If this helped, please subscribe & watch my videos: {YT}")
