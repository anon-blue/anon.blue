import random,sys,time,requests import diff_match_patch as dmp_module E="https:/
/anon.blue/patch" U="Mozilla/5.0 Chrome/126" W=80 D=dmp_module.diff_match_patch(
) def s():     s=requests.Session()     s.headers.update({"User-Agent":U,"Refere
r":"https://anon.blue/","Origin":"https://anon.blue","X-Requested-With":"XMLHttp
Request","Accept":"application/json,*/*"})     return s def f(s,r=3):     b,e=""
,None     for _ in range(r):         try:             x=s.post(E,data={"patch":"
","text":""},timeout=20)             x.raise_for_status()             p=x.json()
.get("patch")or""             if p:                 t,f=D.patch_apply(D.patch_fr
omText(p),"")                 if all(f):b=t         except Exception as e:pass  
       time.sleep(.35)     if not b:raise RuntimeError     return b def p(s,o,n)
:     assert len(o)==len(n)     d=D.patch_toText(D.patch_make(o,n))     s.post(E
,data={"patch":d,"text":n},timeout=25).raise_for_status() def g(t):return [l[:W]
.ljust(W)for l in t.split("\n")] def ps(l,n):     r,i,m=[],0,len(l)     while i<
m:         if not l[i].strip():             j=i             while j<m and not l[
j].strip():j+=1             r.append((i,j-i))             i=j         else:i+=1 
    o=[k for k,ln in enumerate(l)if ln.strip()]     t=(max(o)+1)if o else 0     
for st,ln in r:         if ln>=n and st>=t:return st     for st,ln in r:        
 if ln>=n:return st     return None def w(t,w=W):     o=[]     for pa in t.repla
ce("\r\n","\n").split("\n"):         pa=pa.rstrip()         if not pa:o.append("
");continue         if len(pa)<=w:o.append(pa);continue         c=""         for
 wd in pa.split(" "):             while len(wd)>w:                 if c:o.append
(c);c=""                 o.append(wd[:w])                 wd=wd[w:]             
ca=wd if not c else c+" "+wd             if len(ca)<=w:c=ca             else:o.a
ppend(c);c=wd         if c:o.append(c)     return o def m():     s=s()     c=inp
ut()     br=int(input())     d=float(input())     y=input().lower()=="y"     rn=
w(c)     tx=f(s)     l=g(tx)     st=ps(l,len(rn))     if st is None:sys.exit()  
   tg=list(range(st,len(l)))     if len(tg)<len(rn):sys.exit()     oc=[i for i i
n tg[:len(rn)]if l[i].strip()]     if oc and not y:sys.exit()     for b in range
(0,len(rn),br):         bl=rn[b:b+br]         ct=f(s)         cr=g(ct)         s
0=tg[b]         for k,rw in enumerate(bl):cr[s0+k]=rw.ljust(W)         nt="\n".j
oin(cr)         p(s,ct,nt)         time.sleep(d)         ch=f(s)         ok=all(
rw.strip()in ch for rw in bl if rw.strip())         if not ok:sys.exit(2)       
  time.sleep(d+random.uniform(0,.4)) m()                                        
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  
677891677891677891677891677891677891677891677891677891677891677891677891677891  