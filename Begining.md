## Si ya tienes la clave
 ```
 eval "$(ssh-agent -s)"
 ```
 ## Agente 
``` 
ssh-add ~/.ssh/id_ed25519 
```
 ## Cat 
```
 cat ~/.ssh/id_ed25519.pub 
``` 
## Login
 ``` 
    ssh -T git@github.com
 ``` 
## Github
 ```
 git remote add origin git@github.com:stevendevs/hotwires.git
  git status
 git add . git commit -m "" 
git branch -M main 
git push -u origin main 
```
