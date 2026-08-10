![[wxpkhhp0j3u41.png]]
# 🦇 The Batcomputer Main Terminal

```dataviewjs
// 1. GATHER WAYNETECH TELEMETRY
let allFiles = dv.pages();
let totalXP = 0;
let domains = {
    "Arkham": { xp: 0, color: "#9333ea" },       
    "Iceberg": { xp: 0, color: "#38bdf8" },      
    "WayneRnD": { xp: 0, color: "#facc15" },     
    "Ace": { xp: 0, color: "#22c55e" },          
    "GCPD": { xp: 0, color: "#3b82f6" },         
    "WayneTech": { xp: 0, color: "#64748b" },    
    "WayneManor": { xp: 0, color: "#ef4444" },   
    "Batcomputer": { xp: 0, color: "#06b6d4" }   
};

let closedCount = 0;
let openOps = 0;

allFiles.forEach(p => {
    if (p.xp && p.status === "Closed") {
        totalXP += p.xp;
        closedCount++;
        if (p.domain && domains[p.domain]) {
            domains[p.domain].xp += p.xp;
        }
    } else if (p.status === "Open" || p.status === "Building") {
        openOps++;
    }
});

// 2. RANK & PROGRESS MATH
let rank = "Street-Level Vigilante";
if (totalXP >= 1000) rank = "Masked Detective";
if (totalXP >= 5000) rank = "Gotham's Protector";
if (totalXP >= 15000) rank = "The Dark Knight";
if (totalXP >= 30000) rank = "Legend of Gotham";

// Calculate dynamic thresholds
let nextTier = 1000;
if (totalXP >= 1000) nextTier = 5000;
if (totalXP >= 5000) nextTier = 15000;
if (totalXP >= 15000) nextTier = 30000;
if (totalXP >= 30000) nextTier = totalXP; 

let progressPct = (totalXP >= 30000) ? 100 : Math.round((totalXP / nextTier) * 100);
let radius = 40;
let circumference = 2 * Math.PI * radius;
let offset = circumference - (progressPct / 100) * circumference;

// 3. RENDER HUD UI (Unindented to prevent Markdown code block rendering)
let hud = `<div style="background: #090d16; padding: 20px; border-radius: 8px; border: 1px solid #1e293b; font-family: monospace; color: #e2e8f0;">
<div style="display: flex; justify-content: space-between; border-bottom: 1px solid #1e293b; padding-bottom: 10px; margin-bottom: 20px;">
<span style="color: #38bdf8; font-weight: bold; font-size: 1.2em;">🦇 WAYNETECH OS // SYSTEM ONLINE</span>
<span style="color: #4ade80;">ACTIVE OPS: ${openOps}</span>
</div>
<!-- Stats & Ring Chart -->
<div style="display: flex; gap: 20px; flex-wrap: wrap; align-items: center; margin-bottom: 20px;">
<div style="position: relative; width: 100px; height: 100px;">
<svg width="100" height="100" viewBox="0 0 100 100">
<circle cx="50" cy="50" r="${radius}" stroke="#1e293b" stroke-width="8" fill="none" />
<circle cx="50" cy="50" r="${radius}" stroke="#facc15" stroke-width="8" fill="none" stroke-dasharray="${circumference}" stroke-dashoffset="${offset}" stroke-linecap="round" transform="rotate(-90 50 50)" style="transition: 1s;" />
</svg>
<div style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; display: flex; flex-direction: column; align-items: center; justify-content: center;">
<span style="color: #facc15; font-weight: bold;">${progressPct}%</span>
</div>
</div>
<div style="flex-grow: 1;">
<div style="font-size: 0.8em; color: #94a3b8;">CURRENT DESIGNATION</div>
<div style="font-size: 1.5em; font-weight: bold; color: #f8fafc; margin-bottom: 5px;">${rank}</div>
<div style="display: flex; gap: 15px;">
<div><span style="color: #94a3b8;">TOTAL XP:</span> <span style="color: #facc15; font-weight: bold;">${totalXP}</span></div>
<div><span style="color: #94a3b8;">NEXT TIER:</span> <span style="color: #f8fafc;">${nextTier} XP</span></div>
<div><span style="color: #94a3b8;">CASES CLOSED:</span> <span style="color: #38bdf8;">${closedCount}</span></div>
</div>
</div>
</div>
<!-- Domain Distribution Bar Chart -->
<div style="font-size: 0.8em; color: #94a3b8; margin-bottom: 10px;">XP DISTRIBUTION BY DISTRICT</div>
<div style="display: flex; flex-direction: column; gap: 8px;">`;

// Generate bars for domains with > 0 XP
let maxDomXP = Math.max(...Object.values(domains).map(d => d.xp), 1);
for (let key in domains) {
    if (domains[key].xp > 0) {
        let pct = Math.round((domains[key].xp / maxDomXP) * 100);
        hud += `<div style="display: flex; align-items: center; font-size: 0.8em;">
<div style="width: 100px; color: #cbd5e1;">${key}</div>
<div style="flex-grow: 1; background: #1e293b; height: 10px; border-radius: 4px; overflow: hidden; margin: 0 10px;">
<div style="background: ${domains[key].color}; width:${pct}%; height: 100%; border-radius: 4px;"></div>
</div>
<div style="width: 50px; text-align: right; color: ${domains[key].color}; font-weight: bold;">${domains[key].xp}</div>
</div>`;
    }
}

hud += `</div></div>`;
dv.el("div", hud);
```

---

### 🚨 Active Operations (In Progress)
```dataview
TABLE domain AS "District", xp AS "Bounty", date_opened AS "Date Assigned"
FROM ""
WHERE (status = "Open" OR status = "Building") AND !contains(file.folder, "Templates")
SORT xp DESC
```

---

### 🏆 Badge Cabinet
```dataview
LIST "Unlocked: " + date_earned
FROM "07-Badges"
SORT date_earned DESC
```

---

### 🗓️ Weekly Consistency Check
```dataview
TABLE type, xp AS "XP", date_closed AS "Date"
FROM ""
WHERE status = "Closed" AND !contains(file.folder, "Templates") AND date_closed >= date(today) - dur(7 days)
SORT date_closed DESC
```

---
	
### 📡 Vulnerability Radar (Completed Exploits)
```dataview
TABLE length(rows) AS "Exploits Executed"
FROM "01-Arkham-Asylum" OR "02-Iceberg-Lounge"
WHERE status = "Closed"
FLATTEN file.tags AS Tags
WHERE contains(Tags, "#vuln")
GROUP BY Tags AS "Vulnerability Class"
SORT length(rows) DESC
```

