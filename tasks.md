# Lab 1 tasks

## 1. Create two directories and move all files instead of copying

Commands used:

```bash
cd /home
mkdir my_dir
cd my_dir
touch my_file.txt
chmod 777 my_file.txt
cd ..
mkdir another_dir
mv my_dir/* another_dir/
rmdir my_dir
cd another_dir
ls





## GitHub steps

From inside `lab1-unix-commands`:

```bash
git init
git add README.md commands.txt tasks.md
git commit -m "Add Lab 1 – UNIX terminal commands"
git branch -M main
git remote add origin git@github.com:YOUR_USERNAME/lab1-unix-commands.git
git push -u origin main
