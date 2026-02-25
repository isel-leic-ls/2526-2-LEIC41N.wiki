
***
## Conceitos a reter
### GIT
* Necessidade de repositórios código e gestão de versões
* CVS, Source Safe, Subversion, GIT
* Variações GIT: Github, Gitlab, BitBucket, ...
* Generalidades da arquitetura GIT
* Gestão de conflitos

![](https://github.com/isel-leic-ls/FSTN/blob/main/images/git.jpeg)

### Comandos comuns GIT
> **Creates a new Git repository**

```shell
git init
```

> **Displays the state of the working directory and the staging area**

```shell
git status
```

> **adds a change in the working directory to the staging area**

```shell
git add filename
```
```shell
git add *
```

> **Save your changes to the local repository**

```shell
git commit -m <message>
```

> **stages and commits all the modified files in one command**

```shell
git commit -am <message>
```

> **Point to an existing repo and make a clone or copy of that repo at in a new directory**

```shell
git clone <repo url>
git clone https://github.com/isel-leic-ls/FSTN.git
```

> **Upload local repository content to a remote repository**

```shell
git push
```

> **Fetch and download content from a remote repository and immediately update the local repository to match that content**

```shell
git pull
git pull <remote_repo> <remote_branch> [--allow-unrelated-histories]
git pull common main --allow-unrelated-histories
```

> **Switch for a specific tag/Branch**
```shell
git checkout <branch_name>
```

> **Add a remote repo**
```shell
git remote add <name> <url>
git remote add common https://github.com/isel-leic-ls/2425-2-common.git
```


> **Incorporates changes from the named commits into the current branch**
```shell
git merge <branch_name>
```

> **Create a tag with the identifier 0.0.0 and publish it to the group repo**
```shell
git tag -a 0.0.0 -m "Version 0.0.0".
git push origin 0.0.0.
```
<br>
<br>


## Gestão de conflitos

![](https://preview.redd.it/ph9hij6834u81.jpg?auto=webp&s=83711a63c4dc9b3f095b4a6ffbe271ef7c42a130)

<table>
<tr>
<th width=20%>Ação</th>
<th width=40%>User 1</th>
<th width=40%>User 2</th>
</td>

<tr>
<td>
Clonar repo
</td>
<td>
</td>
<td>
git clone https://github.com/isel-leic-ls/FSTN.git
</td>
</tr>

<tr>
<td>
Alterar ficheiro file1.txt
</td>
<td>
vim file1.txt
</td>
<td>
</td>
</tr>

<tr>
<td>
Alterar ficheiro file1.txt
</td>
<td>
</td>
<td>
vim file1.txt
</td>
</tr>

<tr>
<td>
Commit
</td>
<td>
git commit -am change1
</td>
<td>
</td>
</tr>

<tr>
<td>
Push
</td>
<td>
git push
</td>
<td>
</td>
</tr>

<tr>
<td>
U2 Commit
</td>
<td>
</td>
<td>
git commit -am change2
</td>
</tr>

<tr>
<td>
Push
</td>
<td>
</td>
<td>
<b>git push</b>
<br>
<br>
<i>
error: failed to push some refs to 'https://github.com/isel-leic-ls/FSTN.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
</i>
</td>
</tr>

<tr>
<td>
Pull changes
</td>
<td>
</td>
<td>
<b>git pull</b>
<br>
<br>
<i>
Auto-merging mergeDemo/file1.txt
CONFLICT (content): Merge conflict in mergeDemo/file1.txt
Automatic merge failed; fix conflicts and then commit the result.
</i>
</td>
</tr>

<tr>
<td>
Editar conflitos ficheiro file1.txt
</td>
<td>
</td>
<td>
<b>vim file1.txt</b>
<br>
<br>
<<<<<<< HEAD<br>
ALTERADO POR USER 1<br>
=======<br>
ALTERADO POR USER 2<br>
>>>>>>> 796cd0a1b1e0c97a3069f00708bc71eae3621059<br>
</td>
</tr>

<tr>
<td>
Commit U2
</td>
<td>
</td>
<td>
git commit -am conflitos
</td>
</tr>

<tr>
<td>
Push U2
</td>
<td>
</td>
<td>
git push
</td>
</tr>

<tr>
<td>
Pull U1
</td>
<td>
git pull
</td>
<td>
</td>
</tr>

<tr>
<td>
visualizar
</td>
<td>
<b>cat file1.txt</b>
<br>
<br>
file 1<br>
ALTERADO POR USER 1<br>
ALTERADO POR USER 2<br>
</td>
<td>
</td>
</tr>



<tr>
<td>
</td>
<td>
</td>
<td>
</td>
</tr>


</table>
