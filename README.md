# 🚀 Cache Simulator — Page Replacement Algorithm Visualizer

This project is an interactive **Cache / Page Replacement Simulator** built using **React**.  
It visualizes how different **OS page replacement algorithms** work by simulating cache behavior step-by-step.

---

## ✨ Features

✅ Set custom cache size  
✅ Select replacement algorithms  
✅ Enter your own reference string  
✅ Load built-in sample inputs  
✅ Step-by-step simulation  
✅ Play / Pause / Reset controls  
✅ Real-time cache visualization (hits, misses, evictions)  
✅ Compare algorithms with graphs  
✅ Export results as JSON  
✅ Clean Tailwind UI  

---

## 🧠 Supported Algorithms

| Algorithm | Meaning | Summary |
|----------|--------|--------|
| FIFO | First-In-First-Out | Evicts the oldest page |
| LRU | Least Recently Used | Evicts page not used longest |
| LFU | Least Frequently Used | Evicts least accessed page |
| Optimal | Optimal Page | Evicts page used farthest in future |
| Clock | Second Chance | LRU approximation using reference bits |
| Random | Random Choice | Selects random page to evict |

---

## 📊 What You Can Do

- 🔧 Tune cache parameters  
- 🎯 Load different access patterns  
- 🎮 Watch the simulation live  
- 📈 Compare performance of all algorithms  
- 💾 Export history + stats  

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|--------|
| ⚛️ React | Frontend UI |
| 🎨 Tailwind CSS | Styling |
| 📊 Recharts | Graphs & data visualization |
| 🧾 Lucide Icons | Icons |

---

## 🧪 Sample Input Strings

| Behavior | Sample |
|---------|--------|
Simple | `7,0,1,2,0,3,0,4,2,3,0,3,2,1,2,0,1,7,0,1`  
Sequential | `1,2,3,4,5,6,7,8,9,10`  
Looping | `1,2,3,4,1,2,3,4...`  
Locality | `1,2,1,3,1,2,1,4...`  

---

## 🏃 Run Locally

```bash
git clone <repo-url>
cd cache-simulator
npm install
npm start
```

---

## 📦 Build For Production

```bash
npm run build
```

Deploy on: **Vercel / Netlify / GitHub Pages**

---

## 🎯 Purpose

This tool helps students and developers **understand memory management and page replacement algorithms** visually — making OS concepts easier to grasp.

---

### ⭐ If you like this project, please give it a star!
