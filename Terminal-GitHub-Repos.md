## Create a new repository on the command line

echo "# dribbble" >> README.md

git init

git add README.md

git commit -m "first commit"

git remote add origin https://github.com/thaitwo/dribbble.git

git push -u origin master

## Push an existing repository from the command line

git remote add origin https://github.com/thaitwo/dribbble.git

git push -u origin master
