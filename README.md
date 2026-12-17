import os
os.makedirs("assets", exist_ok=True)

R="#ff1f3d"; BG="#16030a"
CSS='<style>.p{animation:pop .7s cubic-bezier(.3,1.9,.5,1) both,beat 2.4s ease-in-out infinite;transform-box:fill-box;transform-origin:center}@keyframes pop{from{opacity:0;scale:0}to{opacity:1;scale:1}}@keyframes beat{15%{scale:1.08}30%{scale:1}}@media(prefers-reduced-motion:reduce){*{animation:none!important}}text{font-family:\'Arial Rounded MT Bold\',\'Trebuchet MS\',sans-serif;font-weight:900}</style>'

def p(body,i,step=.12):
    return f'<g class="p" style="animation-delay:{i*step:.2f}s,{1+i*step:.2f}s">{body}</g>'

def save(n,w,h,b,label):
    with open(f"assets/{n}.svg","w",encoding="utf-8") as f:
        f.write(f'<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 {w} {h}" width="{w}" height="{h}" role="img" aria-label="{label}">{CSS}{b}</svg>')

def T(x,y,s,size,fill="#fff",stroke=R,sw=0,a="middle"):
    return f'<text x="{x}" y="{y}" font-size="{size}" text-anchor="{a}" fill="{fill}" stroke="{stroke}" stroke-width="{sw}" stroke-linejoin="round" paint-order="stroke">{s}</text>'

def bubbles(pts):
    return "".join(p(f'<circle cx="{x}" cy="{y}" r="{r}" fill="{R}" opacity=".6"/>',i,.3) for i,(x,y,r) in enumerate(pts))

# Banner
N="M0 130V0L80 130V0"
L=[("M0 0V130M70 0L0 75M24 50L70 130",0),("M0 30L35 0V130",130),(N,225),("M88 22C60-12 0 0 0 65C0 140 90 150 90 75H52",365),("M0 0V130M0 0H20C105 0 105 130 20 130H0",555),("M0 0L40 62L80 0M40 62V130",695),("M0 0V130H62",835),("M0 130L45 0L90 130M22 85H68",957),(N,1107)]
S='fill="none" stroke-linecap="round" stroke-linejoin="round"'
b=f'<rect width="1200" height="340" rx="36" fill="{BG}"/>'+bubbles([(60,70,26),(150,270,14),(1140,80,34),(1060,280,20),(360,45,10),(840,295,12)])
b+='<g transform="translate(95 75) scale(.85)">'
for i,(d,x) in enumerate(L):
    b+=f'<g transform="translate({x} 0)">'+p(f'<path d="{d}" {S} stroke="#fff" stroke-width="58"/><path d="{d}" {S} stroke="{R}" stroke-width="40"/><path d="{d}" {S} stroke="#fff" stroke-width="7" opacity=".6" transform="translate(-8 -7)"/>',i)+'</g>'
b+='</g>'+T(600,285,"FULL-STACK DEVELOPER",30)
save("banner",1200,340,b,"K1NG DYLAN, full-stack developer")

# Section headings
for n,s in [("about","ABOUT ME"),("tech","TECHNOLOGIES"),("projects","FEATURED PROJECTS"),("stats","GITHUB STATS"),("contact","CONTACT ME")]:
    save(n,800,90,p(f'<rect x="120" y="12" width="560" height="66" rx="33" fill="{R}" stroke="#fff" stroke-width="5"/>'+T(400,57,s,34,sw=5,stroke="#7a0014"),0),s)

# Skills
tech=["HTML","CSS","JavaScript","TypeScript","PHP","C","Git","GitHub","Node.js","MySQL"]
b="".join(p(f'<rect x="{10+(i%5)*160}" y="{10+(i//5)*80}" width="140" height="60" rx="30" fill="{R}" stroke="#fff" stroke-width="4"/>'+T(80+(i%5)*160,48+(i//5)*80,s,21),i) for i,s in enumerate(tech))
save("skills",800,170,b,", ".join(tech))

# Project cards
for n,title,sub,items in [("cloud-ai","CLOUD AI","AI-powered digital platform",["AI Assistant","Image Generation","CLOUD CODE","Saved Chats","3D Generation","PowerPoint Tools"]),("newmv","NEWMV+","Modern movie website",["Movie Search","Movie Discovery","User Profiles","Watchlist","Movie Categories"])]:
    b=f'<rect x="8" y="8" width="384" height="384" rx="30" fill="{BG}" stroke="{R}" stroke-width="6"/>'+p(T(200,75,title,44,sw=10),0)+T(200,112,sub,18,"#ffb3bd")
    b+="".join(p(f'<circle cx="80" cy="{153+i*34}" r="8" fill="{R}"/>'+T(102,160+i*34,s,20,a="start"),i+1) for i,s in enumerate(items))
    save(n,400,400,b,f"{title}: {sub}. "+", ".join(items))

# README
def img(n,w="100%",alt=""):
    return f'<img src="./assets/{n}.svg" width="{w}" alt="{alt}"/>'

def head(n,alt):
    return f'\n<div align="center">{img(n,"70%",alt)}</div>\n\n'

q="theme=radical&hide_border=true&bg_color=16030a&title_color=ff1f3d&icon_color=ff1f3d&text_color=ffffff"
m=f'''<div align="center">

{img("banner",alt="K1NG DYLAN, full-stack developer")}

<img src="https://readme-typing-svg.demolab.com?font=Rubik+Bubbles&size=28&duration=2500&pause=900&color=FF1F3D&center=true&vCenter=true&width=700&lines=Welcome+to+my+GitHub;Artificial+Intelligence;Movie+Platform+Development;Build.+Innovate.+Inspire." alt="Welcome to my GitHub"/>

<br/>

<a href="https://github.com/k1ngdilan"><img src="https://img.shields.io/badge/GITHUB-k1ngdilan-ff1f3d?style=for-the-badge&logo=github&logoColor=white&labelColor=16030a" alt="GitHub"/></a>
<img src="https://img.shields.io/badge/LOCATION-KIGALI%2C+RWANDA-ff1f3d?style=for-the-badge&labelColor=16030a" alt="Kigali, Rwanda"/>
<img src="https://komarev.com/ghpvc/?username=k1ngdilan&label=PROFILE+VISITS&color=ff1f3d&style=for-the-badge" alt="Profile visits"/>

</div>
{head("about","About me")}```javascript
const developer = {{
    name: "KING DYLAN",
    username: "k1ngdilan",
    location: "Kigali, Rwanda",
    interests: ["Artificial Intelligence", "Web Development", "Movie Platforms", "Software Development"],
    projects: ["CLOUD AI", "NEWMV+"]
}};
