# Exam Seating Search – Fall 2026

Static site: `index.html` + `students.js` (4,679 students, 23,125 paper entries parsed from the seating-plan PDF).

## Deploy
```
npm i -g vercel
cd seating-search
vercel --prod
```
Or push this folder to GitHub and import it at vercel.com/new (Framework preset: **Other**, no build command, output dir = root).

## Update data
Replace `students.js` (format: `window.STUDENTS=` followed by `[{"n":name,"r":roll,"e":[[code,course,section,date,time,teacher,seat],...]}]`) and redeploy.
