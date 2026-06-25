# factory-expense-dashboard
factory-expense-dashboard
<div style="padding: 1rem 0;">
  <h2 class="sr-only">麵包工廠收支儀表板,含大分類、憑證類別、固定項目一鍵帶入、趨勢與憑證核對統計</h2>

  <div style="display:flex; align-items:center; justify-content:space-between; margin-bottom:1rem; flex-wrap:wrap; gap:8px;">
    <div style="display:flex; gap:8px; align-items:center;">
      <label style="font-size:13px; color:var(--color-text-secondary);">月份</label>
      <select id="f-month" style="width:auto;"></select>
    </div>
    <div style="display:flex; gap:8px;">
      <button id="fixed-btn" style="width:auto;"><i class="ti ti-calendar-repeat" aria-hidden="true" style="vertical-align:-2px; margin-right:4px;"></i>帶入本月固定項目</button>
      <button id="toggle-form" style="width:auto;"><i class="ti ti-plus" aria-hidden="true" style="vertical-align:-2px; margin-right:4px;"></i>記一筆</button>
    </div>
  </div>

  <div id="form-wrap" style="background:var(--color-background-primary); border:0.5px solid var(--color-border-tertiary); border-radius:var(--border-radius-lg); padding:1rem 1.25rem; margin-bottom:1.5rem; display:none;">
    <div style="display:grid; grid-template-columns:1fr 1fr 1fr; gap:10px; margin-bottom:10px;">
      <div><label style="font-size:13px; color:var(--color-text-secondary); display:block; margin-bottom:4px;">日期</label><input type="date" id="f-date" style="width:100%;" /></div>
      <div><label style="font-size:13px; color:var(--color-text-secondary); display:block; margin-bottom:4px;">類型</label><select id="f-type" style="width:100%;"><option value="out">支出</option><option value="in">收入</option></select></div>
      <div><label style="font-size:13px; color:var(--color-text-secondary); display:block; margin-bottom:4px;">大分類</label><select id="f-cat" style="width:100%;"><option>原物料</option><option>包材</option><option>人事</option><option>租金水電</option><option>運輸</option><option>雜費</option><option>資本/開辦支出</option><option>銷售收入</option><option>其他收入</option></select></div>
    </div>
    <div style="display:grid; grid-template-columns:1fr 1fr 1fr; gap:10px; margin-bottom:10px;">
      <div><label style="font-size:13px; color:var(--color-text-secondary); display:block; margin-bottom:4px;">品項</label><input type="text" id="f-item" placeholder="如 麵粉" style="width:100%;" /></div>
      <div><label style="font-size:13px; color:var(--color-text-secondary); display:block; margin-bottom:4px;">廠商/細項</label><input type="text" id="f-vendor" placeholder="如 豐盟" style="width:100%;" /></div>
      <div><label style="font-size:13px; color:var(--color-text-secondary); display:block; margin-bottom:4px;">金額</label><input type="number" id="f-amt" placeholder="0" min="0" step="1" style="width:100%;" /></div>
    </div>
    <div style="display:grid; grid-template-columns:1fr 1fr 1fr; gap:10px; margin-bottom:12px;">
      <div><label style="font-size:13px; color:var(--color-text-secondary); display:block; margin-bottom:4px;">憑證類別</label><select id="f-voucher" style="width:100%;"><option>進項發票</option><option>收據</option><option value="無憑證" selected>無憑證</option></select></div>
      <div><label style="font-size:13px; color:var(--color-text-secondary); display:block; margin-bottom:4px;">記帳人</label><input type="text" id="f-who" placeholder="姓名" style="width:100%;" /></div>
      <div style="display:flex; align-items:flex-end;"><button id="add-btn" style="width:100%;">新增</button></div>
    </div>
  </div>

  <div style="display:grid; grid-template-columns:repeat(4,minmax(0,1fr)); gap:12px; margin-bottom:1rem;">
    <div style="background:var(--color-background-secondary); border-radius:var(--border-radius-md); padding:1rem;"><div style="font-size:13px; color:var(--color-text-secondary);">營運支出</div><div id="op-out" style="font-size:22px; font-weight:500; color:var(--color-text-danger);">$0</div></div>
    <div style="background:var(--color-background-secondary); border-radius:var(--border-radius-md); padding:1rem;"><div style="font-size:13px; color:var(--color-text-secondary);">資本/開辦</div><div id="cap-out" style="font-size:22px; font-weight:500;">$0</div></div>
    <div style="background:var(--color-background-secondary); border-radius:var(--border-radius-md); padding:1rem;"><div style="font-size:13px; color:var(--color-text-secondary);">本月收入</div><div id="sum-in" style="font-size:22px; font-weight:500; color:var(--color-text-success);">$0</div></div>
    <div style="background:var(--color-background-secondary); border-radius:var(--border-radius-md); padding:1rem;"><div style="font-size:13px; color:var(--color-text-secondary);">營運淨額</div><div id="net" style="font-size:22px; font-weight:500;">$0</div></div>
  </div>

  <div style="background:var(--color-background-info); border-radius:var(--border-radius-md); padding:10px 14px; margin-bottom:1.5rem; display:flex; gap:16px; flex-wrap:wrap; font-size:13px;">
    <span style="color:var(--color-text-info);"><i class="ti ti-receipt" aria-hidden="true" style="vertical-align:-2px;"></i> 憑證核對(本月支出)</span>
    <span style="color:var(--color-text-info);">進項發票 <b id="v-inv">$0</b></span>
    <span style="color:var(--color-text-info);">收據 <b id="v-rec">$0</b></span>
    <span style="color:var(--color-text-info);">無憑證 <b id="v-none">$0</b></span>
    <span style="color:var(--color-text-info);">可入外帳 <b id="v-acct">$0</b></span>
  </div>

  <div style="display:grid; grid-template-columns:1fr 1fr; gap:16px; margin-bottom:1.5rem;">
    <div style="background:var(--color-background-primary); border:0.5px solid var(--color-border-tertiary); border-radius:var(--border-radius-lg); padding:1rem 1.25rem;">
      <div style="font-size:14px; font-weight:500; margin-bottom:12px;">月支出:營運 vs 資本</div>
      <div style="position:relative; height:200px;"><canvas id="trend"></canvas></div>
    </div>
    <div style="background:var(--color-background-primary); border:0.5px solid var(--color-border-tertiary); border-radius:var(--border-radius-lg); padding:1rem 1.25rem;">
      <div style="font-size:14px; font-weight:500; margin-bottom:12px;">本月營運支出佔比</div>
      <div style="position:relative; height:200px;"><canvas id="pie"></canvas></div>
    </div>
  </div>

  <div style="background:var(--color-background-primary); border:0.5px solid var(--color-border-tertiary); border-radius:var(--border-radius-lg); padding:1rem 1.25rem; margin-bottom:1.5rem;">
    <div style="font-size:14px; font-weight:500; margin-bottom:12px;">本月分類統計</div>
    <div id="cat-stats" style="display:flex; flex-direction:column; gap:8px;"></div>
  </div>

  <div style="display:flex; align-items:center; justify-content:space-between; margin-bottom:8px;">
    <div style="font-size:14px; font-weight:500;">明細</div>
    <span id="count" style="font-size:13px; color:var(--color-text-tertiary);"></span>
  </div>
  <div id="empty" style="text-align:center; padding:2rem 0; color:var(--color-text-tertiary); font-size:14px;">本月尚無紀錄,點「帶入本月固定項目」或「記一筆」開始</div>
  <table id="tbl" style="width:100%; border-collapse:collapse; font-size:13px; display:none; table-layout:fixed;">
    <thead><tr style="border-bottom:0.5px solid var(--color-border-secondary); text-align:left; color:var(--color-text-secondary);">
      <th style="padding:8px 6px; width:42px;">日</th><th style="padding:8px 6px; width:78px;">分類</th><th style="padding:8px 6px;">品項/廠商</th><th style="padding:8px 6px; width:64px;">憑證</th><th style="padding:8px 6px; width:80px; text-align:right;">金額</th><th style="padding:8px 6px; width:32px;"></th>
    </tr></thead>
    <tbody id="rows"></tbody>
  </table>

  <script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js"></script>
  <script>
  (function(){
    const KEY='ledger2:entries';
    let entries=[], trendChart=null, pieChart=null;
    const $=id=>document.getElementById(id);
    const fmt=n=>'$'+Math.round(n).toLocaleString();
    const today=new Date().toISOString().slice(0,10);
    $('f-date').value=today;
    const css=v=>getComputedStyle(document.documentElement).getPropertyValue(v).trim();
    const OPCATS=['原物料','包材','人事','租金水電','運輸','雜費'];
    const CAPCAT='資本/開辦支出';
    const INCAT=['銷售收入','其他收入'];
    const PIE=['#7F77DD','#1D9E75','#D85A30','#378ADD','#EF9F27','#D4537E'];
    const FIXED=[
      {cat:'租金水電',item:'房租',vendor:'',amt:86000,voucher:'進項發票'},
      {cat:'人事',item:'員工午餐',vendor:'供餐(福利)',amt:11000,voucher:'無憑證',note:'$100×5人×22天估列'},
      {cat:'雜費',item:'電信費',vendor:'網路+電話',amt:1083,voucher:'進項發票'},
      {cat:'運輸',item:'停車場',vendor:'',amt:4000,voucher:'進項發票'},
    ];

    function load(){
      try{
        const r=localStorage.getItem(KEY);
        entries=r?JSON.parse(r):[];
      }catch(e){
        entries=[];
      }
      render();
    }
    function save(){
      try{
        localStorage.setItem(KEY,JSON.stringify(entries));
      }catch(e){
        console.error(e);
      }
    }

    function monthsList(){ const s=new Set(entries.map(e=>e.date.slice(0,7))); s.add(today.slice(0,7)); return [...s].sort().reverse(); }
    function last6(){ const out=[]; const d=new Date(today+'T00:00'); for(let i=5;i>=0;i--){ const x=new Date(d.getFullYear(),d.getMonth()-i,1); out.push(x.toISOString().slice(0,7)); } return out; }
    function esc(s){return String(s).replace(/[<>&]/g,c=>({'<':'&lt;','>':'&gt;','&':'&amp;'}[c]));}
    function isCap(e){return e.cat===CAPCAT;}
    function isIn(e){return e.type==='in';}

    function render(){
      const sel=$('f-month'), prev=sel.value, months=monthsList();
      sel.innerHTML=months.map(m=>'<option value="'+m+'">'+m+'</option>').join('');
      if(months.includes(prev)) sel.value=prev;
      const m=sel.value;
      const inM=entries.filter(e=>e.date.slice(0,7)===m).sort((a,b)=>b.date.localeCompare(a.date)||b.id-a.id);

      let op=0,cap=0,inc=0;
      inM.forEach(e=>{ if(isIn(e))inc+=e.amt; else if(isCap(e))cap+=e.amt; else op+=e.amt; });
      $('op-out').textContent=fmt(op); $('cap-out').textContent=fmt(cap); $('sum-in').textContent=fmt(inc);
      const net=inc-op; $('net').textContent=(net>=0?'+':'-')+fmt(Math.abs(net));
      $('net').style.color=net>=0?'var(--color-text-success)':'var(--color-text-danger)';

      let vi=0,vr=0,vn=0;
      inM.filter(e=>!isIn(e)).forEach(e=>{ const v=e.voucher; if(v==='進項發票')vi+=e.amt; else if(v==='收據')vr+=e.amt; else vn+=e.amt; });
      $('v-inv').textContent=fmt(vi); $('v-rec').textContent=fmt(vr); $('v-none').textContent=fmt(vn); $('v-acct').textContent=fmt(vi+vr);
      $('count').textContent=inM.length+' 筆';

      const catMap={};
      inM.filter(e=>!isIn(e)&&!isCap(e)).forEach(e=>{catMap[e.cat]=(catMap[e.cat]||0)+e.amt;});
      const catArr=OPCATS.filter(c=>catMap[c]).map(c=>[c,catMap[c]]).sort((a,b)=>b[1]-a[1]);
      const cs=$('cat-stats');
      if(catArr.length===0){ cs.innerHTML='<div style="color:var(--color-text-tertiary); font-size:13px;">本月尚無營運支出</div>'; }
      else{
        cs.innerHTML=catArr.map((c,i)=>{
          const pct=op?Math.round(c[1]/op*100):0;
          return '<div><div style="display:flex; justify-content:space-between; font-size:13px; margin-bottom:3px;"><span>'+esc(c[0])+'</span><span style="color:var(--color-text-secondary);">'+fmt(c[1])+' · '+pct+'%</span></div>'
            +'<div style="height:6px; background:var(--color-background-secondary); border-radius:3px; overflow:hidden;"><div style="height:100%; width:'+pct+'%; background:'+PIE[i%PIE.length]+';"></div></div></div>';
        }).join('');
      }

      const rows=$('rows');
      if(inM.length===0){ $('tbl').style.display='none'; $('empty').style.display='block'; }
      else{
        $('tbl').style.display='table'; $('empty').style.display='none';
        rows.innerHTML=inM.map(e=>{
          const sign=isIn(e)?'+':'-', col=isIn(e)?'var(--color-text-success)':'var(--color-text-danger)';
          const vb = e.voucher==='進項發票'?'background:#E2EFDA;color:#27500A':(e.voucher==='收據'?'background:#E6F1FB;color:#0C447C':'background:#FFF2CC;color:#854F0B');
          const vlabel = isIn(e)?'':('<span style="font-size:11px; padding:1px 6px; border-radius:4px; '+vb+'">'+esc(e.voucher||'無憑證')+'</span>');
          const capTag = isCap(e)?' <span style="font-size:11px; color:var(--color-text-danger);">資本</span>':'';
          return '<tr style="border-bottom:0.5px solid var(--color-border-tertiary);">'
            +'<td style="padding:8px 6px;">'+e.date.slice(8)+'</td>'
            +'<td style="padding:8px 6px;">'+esc(e.cat)+capTag+'</td>'
            +'<td style="padding:8px 6px; overflow:hidden; text-overflow:ellipsis; white-space:nowrap;">'+esc(e.item||'')+(e.vendor?' · '+esc(e.vendor):'')+'</td>'
            +'<td style="padding:8px 6px;">'+vlabel+'</td>'
            +'<td style="padding:8px 6px; text-align:right; white-space:nowrap; color:'+col+';">'+sign+fmt(e.amt)+'</td>'
            +'<td style="padding:8px 6px; text-align:right;"><button data-id="'+e.id+'" class="del" aria-label="刪除" style="border:none; background:none; padding:2px 4px; color:var(--color-text-tertiary); cursor:pointer;"><i class="ti ti-trash" aria-hidden="true"></i></button></td></tr>';
        }).join('');
        rows.querySelectorAll('.del').forEach(b=>b.onclick=()=>del(+b.dataset.id));
      }
      drawCharts(catArr);
    }

    function drawCharts(catArr){
      if(typeof Chart==='undefined') return;
      const grid=css('--color-border-tertiary')||'rgba(0,0,0,0.1)';
      const txt=css('--color-text-secondary')||'#666';
      const months=last6();
      const opD=months.map(mm=>entries.filter(e=>e.date.slice(0,7)===mm&&!isIn(e)&&!isCap(e)).reduce((a,e)=>a+e.amt,0));
      const capD=months.map(mm=>entries.filter(e=>e.date.slice(0,7)===mm&&isCap(e)).reduce((a,e)=>a+e.amt,0));
      if(trendChart) trendChart.destroy();
      trendChart=new Chart($('trend'),{type:'bar',data:{labels:months.map(x=>x.slice(5)+'月'),datasets:[{label:'營運',data:opD,backgroundColor:'#378ADD',borderRadius:3},{label:'資本/開辦',data:capD,backgroundColor:'#D85A30',borderRadius:3}]},options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{labels:{color:txt,font:{size:11},boxWidth:12}}},scales:{x:{stacked:true,grid:{display:false},ticks:{color:txt,font:{size:11}}},y:{stacked:true,grid:{color:grid},ticks:{color:txt,font:{size:11},callback:v=>'$'+(v/1000)+'k'}}}}});

      if(pieChart) pieChart.destroy();
      if(catArr.length){
        pieChart=new Chart($('pie'),{type:'doughnut',data:{labels:catArr.map(c=>c[0]),datasets:[{data:catArr.map(c=>c[1]),backgroundColor:PIE,borderWidth:2,borderColor:css('--color-background-primary')||'#fff'}]},options:{responsive:true,maintainAspectRatio:false,cutout:'60%',plugins:{legend:{position:'right',labels:{color:txt,font:{size:11},boxWidth:12,padding:8}}}}});
      }else{ const c=$('pie'); c.getContext('2d').clearRect(0,0,c.width,c.height); }
    }

    async function add(){
      const amt=parseFloat($('f-amt').value);
      if(!amt||amt<=0){ $('f-amt').focus(); return; }
      const type=$('f-type').value;
      entries.push({id:Date.now(),date:$('f-date').value||today,type:type,cat:$('f-cat').value,item:$('f-item').value.trim(),vendor:$('f-vendor').value.trim(),amt:amt,voucher:type==='in'?'':$('f-voucher').value,who:$('f-who').value.trim()});
      await save(); $('f-amt').value=''; $('f-item').value=''; $('f-vendor').value=''; render();
    }
    async function del(id){ entries=entries.filter(e=>e.id!==id); await save(); render(); }

    async function addFixed(){
      const m=$('f-month').value;
      const exist=new Set(entries.filter(e=>e.date.slice(0,7)===m).map(e=>e.item+'|'+e.cat));
      let added=0;
      FIXED.forEach(f=>{
        if(exist.has(f.item+'|'+f.cat)) return;
        entries.push({id:Date.now()+Math.random(),date:m+'-01',type:'out',cat:f.cat,item:f.item,vendor:f.vendor,amt:f.amt,voucher:f.voucher,who:'固定項目',note:f.note||''});
        added++;
      });
      if(added===0){ $('fixed-btn').textContent='本月已帶入'; setTimeout(()=>{$('fixed-btn').innerHTML='<i class="ti ti-calendar-repeat" style="vertical-align:-2px; margin-right:4px;"></i>帶入本月固定項目';},1500); return; }
      await save(); render();
    }

    $('add-btn').onclick=add;
    $('f-month').onchange=render;
    $('fixed-btn').onclick=addFixed;
    $('toggle-form').onclick=()=>{ const w=$('form-wrap'); w.style.display=w.style.display==='none'?'block':'none'; };
    $('f-type').onchange=()=>{ const inc=$('f-type').value==='in'; $('f-voucher').disabled=inc; };
    $('f-amt').addEventListener('keydown',e=>{if(e.key==='Enter')add();});
    load();
  })();
  </script>
</div>
[factory_expense_dashboard_v2_web.html](https://github.com/user-attachments/files/29335641/factory_expense_dashboard_v2_web.html)
