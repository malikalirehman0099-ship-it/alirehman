<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Ali Rehman Chat</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-database-compat.js"></script>

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Segoe UI}
body{
min-height:100vh;
background:linear-gradient(135deg,#0f2027,#203a43,#2c5364);
display:flex;
justify-content:center;
align-items:center;
color:white;
}
.card{
background:rgba(255,255,255,.08);
backdrop-filter:blur(20px);
padding:30px;
border-radius:22px;
width:340px;
text-align:center;
}
.hidden{display:none}
input,textarea,button{
width:100%;padding:14px;margin:10px 0;
border-radius:14px;border:none;outline:none;
}
input,textarea{background:#111827;color:white}
button{background:#00f5a0;font-weight:600;cursor:pointer}

#messagesPanel,#chatPanel{
position:fixed;top:0;left:0;width:100%;height:100%;
background:#020617;display:none;flex-direction:column;
}
.topbar{padding:18px;color:#00f5a0;font-size:18px}
.friendItem{background:#1e293b;padding:14px;margin:10px;border-radius:14px;cursor:pointer}

.chatArea{flex:1;padding:10px;overflow-y:auto;display:flex;flex-direction:column;gap:8px}
.msg{padding:10px 14px;max-width:80%;border-radius:14px}
.me{align-self:flex-end;background:#00f5a0;color:#000}
.other{align-self:flex-start;background:#1e293b}

.chatInput{display:flex;gap:10px;padding:10px}
.chatInput textarea{flex:1;height:40px}
.chatInput button{width:70px}
.codeBox{font-size:26px;color:#00f5a0;margin:15px 0}
</style>
</head>

<body>

<!-- LOGIN / CREATE -->
<div class="card" id="userPanel">
<h2>Ali Rehman Chat</h2>

<button onclick="showCreate()">Create Account</button>
<button onclick="showLogin()">Login</button>

<div id="createBox" class="hidden">
<input id="newUsername" placeholder="Username">
<input id="newPassword" placeholder="Password">
<button onclick="submitCreate()">Create</button>
</div>

<div id="loginBox" class="hidden">
<input id="loginUsername" placeholder="Username">
<input id="loginPassword" placeholder="Password">
<button onclick="submitLogin()">Login</button>
</div>
</div>

<!-- FRIEND CODE -->
<div class="card hidden" id="codePanel">
<h3>Your Friend Code</h3>
<div class="codeBox" id="myCode"></div>
<p>Share this code</p>
</div>

<!-- MESSAGES -->
<div id="messagesPanel">
<div class="topbar">Messages</div>

<div class="card">
<input id="friendCodeInput" placeholder="Enter Friend Code">
<button onclick="addFriend()">Add Friend</button>
</div>

<div id="messagesList"></div>
</div>

<!-- CHAT -->
<div id="chatPanel">
<div class="topbar" onclick="back()">⬅ <span id="chatFriendName"></span></div>
<div class="chatArea" id="messages"></div>
<div class="chatInput">
<textarea id="msgInput"></textarea>
<button onclick="sendMessage()">Send</button>
</div>
</div>

<script>
firebase.initializeApp({
apiKey:"AIzaSyC_OjsDErBQz7Y9hDCCfgPFP4vVHsQnv8g",
databaseURL:"https://elephantlamd-dd093-default-rtdb.firebaseio.com"
});
const db=firebase.database();

let currentUser="", myCode="", chatId="";

/* UI */
function showCreate(){createBox.classList.remove("hidden")}
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Ali Rehman Chat</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-database-compat.js"></script>

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Segoe UI}
body{
min-height:100vh;
background:linear-gradient(135deg,#0f2027,#203a43,#2c5364);
display:flex;
justify-content:center;
align-items:center;
color:white;
}
.card{
background:rgba(255,255,255,.08);
backdrop-filter:blur(20px);
padding:30px;
border-radius:22px;
width:340px;
text-align:center;
}
.hidden{display:none}
input,textarea,button{
width:100%;padding:14px;margin:10px 0;
border-radius:14px;border:none;outline:none;
}
input,textarea{background:#111827;color:white}
button{background:#00f5a0;font-weight:600;cursor:pointer}

#messagesPanel,#chatPanel{
position:fixed;top:0;left:0;width:100%;height:100%;
background:#020617;display:none;flex-direction:column;
}
.topbar{padding:18px;color:#00f5a0;font-size:18px}
.friendItem{background:#1e293b;padding:14px;margin:10px;border-radius:14px;cursor:pointer}

.chatArea{flex:1;padding:10px;overflow-y:auto;display:flex;flex-direction:column;gap:8px}
.msg{padding:10px 14px;max-width:80%;border-radius:14px}
.me{align-self:flex-end;background:#00f5a0;color:#000}
.other{align-self:flex-start;background:#1e293b}

.chatInput{display:flex;gap:10px;padding:10px}
.chatInput textarea{flex:1;height:40px}
.chatInput button{width:70px}
.codeBox{font-size:26px;color:#00f5a0;margin:15px 0}
</style>
</head>

<body>

<!-- LOGIN / CREATE -->
<div class="card" id="userPanel">
<h2>Ali Rehman Chat</h2>

<button onclick="showCreate()">Create Account</button>
<button onclick="showLogin()">Login</button>

<div id="createBox" class="hidden">
<input id="newUsername" placeholder="Username">
<input id="newPassword" placeholder="Password">
<button onclick="submitCreate()">Create</button>
</div>

<div id="loginBox" class="hidden">
<input id="loginUsername" placeholder="Username">
<input id="loginPassword" placeholder="Password">
<button onclick="submitLogin()">Login</button>
</div>
</div>

<!-- FRIEND CODE -->
<div class="card hidden" id="codePanel">
<h3>Your Friend Code</h3>
<div class="codeBox" id="myCode"></div>
<p>Share this code</p>
</div>

<!-- MESSAGES -->
<div id="messagesPanel">
<div class="topbar">Messages</div>

<div class="card">
<input id="friendCodeInput" placeholder="Enter Friend Code">
<button onclick="addFriend()">Add Friend</button>
</div>

<div id="messagesList"></div>
</div>

<!-- CHAT -->
<div id="chatPanel">
<div class="topbar" onclick="back()">⬅ <span id="chatFriendName"></span></div>
<div class="chatArea" id="messages"></div>
<div class="chatInput">
<textarea id="msgInput"></textarea>
<button onclick="sendMessage()">Send</button>
</div>
</div>

<script>
firebase.initializeApp({
apiKey:"AIzaSyC_OjsDErBQz7Y9hDCCfgPFP4vVHsQnv8g",
databaseURL:"https://elephantlamd-dd093-default-rtdb.firebaseio.com"
});
const db=firebase.database();

let currentUser="", myCode="", chatId="";

/* UI */
function showCreate(){createBox.classList.remove("hidden")}
function showLogin(){loginBox.classList.remove("hidden")}

/* CREATE ACCOUNT */
function submitCreate(){
myCode=Math.floor(100000+Math.random()*900000).toString();

db.ref("Users/"+newUsername.value).set({
password:newPassword.value,
code:myCode
});

currentUser=newUsername.value;
userPanel.style.display="none";
codePanel.classList.remove("hidden");
myCodeBox=myCode;
myCode.innerText=myCode;

setTimeout(()=>{
codePanel.classList.add("hidden");
openMessages();
},5000);
}

/* LOGIN */
function submitLogin(){
db.ref("Users/"+loginUsername.value).get().then(s=>{
if(!s.exists()||s.val().password!==loginPassword.value)
return alert("Wrong login");

currentUser=loginUsername.value;
openMessages();
});
}

/* OPEN MESSAGES */
function openMessages(){
messagesPanel.style.display="flex";
loadFriends();
}

/* ADD FRIEND */
function addFriend(){
let code=friendCodeInput.value;
if(!code) return;

db.ref("Users").once("value").then(s=>{
let found=false;
s.forEach(u=>{
if(u.val().code===code){
found=true;
let other=u.key;
let id=[currentUser,other].sort().join("_");
db.ref("Chats/"+id).set({created:true});
loadFriends();
}
});
if(!found) alert("Invalid code");
});
}

/* LOAD FRIENDS */
function loadFriends(){
messagesList.innerHTML="";
db.ref("Chats").once("value").then(s=>{
s.forEach(c=>{
if(c.key.includes(currentUser)){
let other=c.key.replace(currentUser,"").replace("_","");
messagesList.innerHTML+=
`<div class="friendItem" onclick="openChat('${other}')">${other}</div>`;
}
});
});
}

/* CHAT */
function openChat(friend){
chatFriendName.innerText=friend;
chatId=[currentUser,friend].sort().join("_");
messages.innerHTML="";
messagesPanel.style.display="none";
chatPanel.style.display="flex";

db.ref("Chats/"+chatId+"/messages").off();
db.ref("Chats/"+chatId+"/messages").on("child_added",s=>{
let m=s.val();
let d=document.createElement("div");
d.className="msg "+(m.from===currentUser?"me":"other");
d.textContent=m.text;
messages.appendChild(d);
messages.scrollTop=messages.scrollHeight;
});
}

function sendMessage(){
if(!msgInput.value) return;
db.ref("Chats/"+chatId+"/messages").push({
from:currentUser,
text:msgInput.value
});
msgInput.value="";
}

function back(){
chatPanel.style.display="none";
messagesPanel.style.display="flex";
}
</script>

</body>
</html>function showLogin(){loginBox.classList.remove("hidden")}

/* CREATE ACCOUNT */
function submitCreate(){
myCode=Math.floor(100000+Math.random()*900000).toString();

db.ref("Users/"+newUsername.value).set({
password:newPassword.value,
code:myCode
});

currentUser=newUsername.value;
userPanel.style.display="none";
codePanel.classList.remove("hidden");
myCodeBox=myCode;
myCode.innerText=myCode;

setTimeout(()=>{
codePanel.classList.add("hidden");
openMessages();
},5000);
}

/* LOGIN */
function submitLogin(){
db.ref("Users/"+loginUsername.value).get().then(s=>{
if(!s.exists()||s.val().password!==loginPassword.value)
return alert("Wrong login");

currentUser=loginUsername.value;
openMessages();
});
}

/* OPEN MESSAGES */
function openMessages(){
messagesPanel.style.display="flex";
loadFriends();
}

/* ADD FRIEND */
function addFriend(){
let code=friendCodeInput.value;
if(!code) return;

db.ref("Users").once("value").then(s=>{
let found=false;
s.forEach(u=>{
if(u.val().code===code){
found=true;
let other=u.key;
let id=[currentUser,other].sort().join("_");
db.ref("Chats/"+id).set({created:true});
loadFriends();
}
});
if(!found) alert("Invalid code");
});
