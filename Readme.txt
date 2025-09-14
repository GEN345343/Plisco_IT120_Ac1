master
 mkdir Plisco_IT120_Act1
  492  cd Plisco_IT120_Act1
  493  touch Profile.txt
  494  touch Education.txt
  495  touch Background.txt
  496  touch Readme.txt
  497  touch Test.py
  498  git init
  499  git add .
  500  git commit -m "First commit"
	git add .
git commit -m "first commit"

branch 1

 git checkout Plisco_B1
M       Background.txt
M       Education.txt
M       Profile.txt
M       Readme.txt
M       Test.py
Switched to branch 'Plisco_B1'

Admin@DESKTOP-LSU5CF3 MINGW64 ~/Desktop/Plisco_IT120_Act1 (Plisco_B1)
$ git status
On branch Plisco_B1
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   Background.txt
        modified:   Education.txt
        modified:   Profile.txt
        modified:   Readme.txt
        modified:   Test.py

no changes added to commit (use "git add" and/or "git commit -a")

Admin@DESKTOP-LSU5CF3 MINGW64 ~/Desktop/Plisco_IT120_Act1 (Plisco_B1)
$ git checkout master
M       Background.txt
M       Education.txt
M       Profile.txt
M       Readme.txt
M       Test.py
Switched to branch 'master'

Admin@DESKTOP-LSU5CF3 MINGW64 ~/Desktop/Plisco_IT120_Act1 (master)
$ git add .

Admin@DESKTOP-LSU5CF3 MINGW64 ~/Desktop/Plisco_IT120_Act1 (master)
$ git commit -m "Second commit"
[master 42af0ca] Second commit
 5 files changed, 27 insertions(+)

Admin@DESKTOP-LSU5CF3 MINGW64 ~/Desktop/Plisco_IT120_Act1 (master)
$ git checkout Plisco_B1
Switched to branch 'Plisco_B1'

Admin@DESKTOP-LSU5CF3 MINGW64 ~/Desktop/Plisco_IT120_Act1 (Plisco_B1)
$ git merge master
Updating 543d15e..42af0ca
Fast-forward
 Background.txt |  1 +
 Education.txt  |  4 ++++
 Profile.txt    |  7 +++++++
 Readme.txt     | 13 +++++++++++++
 Test.py        |  2 ++
 5 files changed, 27 insertions(+)

Admin@DESKTOP-LSU5CF3 MINGW64 ~/Desktop/Plisco_IT120_Act1 (Plisco_B1)
$


branch 2

 git checkout Plisco_B2
Switched to branch 'Plisco_B2'

Admin@DESKTOP-LSU5CF3 MINGW64 ~/Desktop/Plisco_IT120_Act1 (Plisco_B2)
$ git merge master
Updating 543d15e..42af0ca
Fast-forward
 Background.txt |  1 +
 Education.txt  |  4 ++++
 Profile.txt    |  7 +++++++
 Readme.txt     | 13 +++++++++++++
 Test.py        |  2 ++
 5 files changed, 27 insertions(+)

Admin@DESKTOP-LSU5CF3 MINGW64 ~/Desktop/Plisco_IT120_Act1 (Plisco_B2)
$ git checkout Plisco_B1 -- Readme.txt

Admin@DESKTOP-LSU5CF3 MINGW64 ~/Desktop/Plisco_IT120_Act1 (Plisco_B2)
$
git add .
git commit -m "Added a new file in branch 2"


branch 3

 git checkout Plisco_B3
Switched to branch 'Plisco_B3'

Admin@DESKTOP-LSU5CF3 MINGW64 ~/Desktop/Plisco_IT120_Act1 (Plisco_B3)
$ git merge master
Updating 543d15e..42af0ca
Fast-forward
 Background.txt |  1 +
 Education.txt  |  4 ++++
 Profile.txt    |  7 +++++++
 Readme.txt     | 13 +++++++++++++
 Test.py        |  2 ++
 5 files changed, 27 insertions(+)

Admin@DESKTOP-LSU5CF3 MINGW64 ~/Desktop/Plisco_IT120_Act1 (Plisco_B3)
$ git rm Test.py
rm 'Test.py'

Admin@DESKTOP-LSU5CF3 MINGW64 ~/Desktop/Plisco_IT120_Act1 (Plisco_B3)
$ git checkout Plisco_B2 -- Readme.txt

Admin@DESKTOP-LSU5CF3 MINGW64 ~/Desktop/Plisco_IT120_Act1 (Plisco_B3)
$


branch 4

git checkout Plisco_B4
Switched to branch 'Plisco_B4'

Admin@DESKTOP-LSU5CF3 MINGW64 ~/Desktop/Plisco_IT120_Act1 (Plisco_B4)
$ git merge master
Updating 543d15e..42af0ca
Fast-forward
 Background.txt |  1 +
 Education.txt  |  4 ++++
 Profile.txt    |  7 +++++++
 Readme.txt     | 13 +++++++++++++
 Test.py        |  2 ++
 5 files changed, 27 insertions(+)

Admin@DESKTOP-LSU5CF3 MINGW64 ~/Desktop/Plisco_IT120_Act1 (Plisco_B4)
$ git rm Test.py
rm 'Test.py'

Admin@DESKTOP-LSU5CF3 MINGW64 ~/Desktop/Plisco_IT120_Act1 (Plisco_B4)
$ git checkout Plisco_B3 -- Readme.txt

Admin@DESKTOP-LSU5CF3 MINGW64 ~/Desktop/Plisco_IT120_Act1 (Plisco_B4)
$

