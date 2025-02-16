In Github create new branch " ChangeGreeting" from main branch

In localrepo , fetched newly created branch 
                 >git fetch --all
Check branch -->  git branch

Switched to new branch
   >git checkout ChangeGreeting
   

Eclipse - made code change.

>git add  .
>git commit -m "GreetingUpdated"

git push --set-upstream origin ChangeGreeting  (git push origin)

In Github,pull request from ChangeGreeting to Main branch (;
     --> approve pullrequest
	 --> merge pullrequest
	 --> delete sourch branc(ChangeGreeting).
	 
