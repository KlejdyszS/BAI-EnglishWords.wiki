Tworzenie Branch-ów, i ich mergowanie.


Aby utworzyć Branch z katalogu master:


git clone [repository adress]

git checkout -b [nazwa_branch-a]



Bezpieczne mergowanie brancha-a:


git checkout master

git pull origin master

git merge test

git push origin master

