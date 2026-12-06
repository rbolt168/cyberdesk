1. Create a new GitHub repo, upload ALL files in this folder (keep .github/workflows/apk.yml).
2. Open the Actions tab, wait for "Build APK" to finish (~5 min).
3. Open the run, download artifact "desk-display-apk", unzip, copy app-debug.apk to the tablet and install it
   (allow "install unknown apps").
Google Sheet columns: A = deadline, B = task, C = done (TRUE/FALSE).
Apps Script:
function doGet(){const v=SpreadsheetApp.getActiveSheet().getDataRange().getValues().filter(r=>r[1]!=='');return ContentService.createTextOutput(JSON.stringify(v.map(r=>({when:String(r[0]),text:String(r[1]),done:r[2]===true||r[2]==='TRUE'})))).setMimeType(ContentService.MimeType.JSON)}
function doPost(e){const t=JSON.parse(e.postData.contents),s=SpreadsheetApp.getActiveSheet();s.clear();if(t.length)s.getRange(1,1,t.length,3).setValues(t.map(x=>[x.when,x.text,x.done]));return ContentService.createTextOutput('ok')}
