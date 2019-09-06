Basic workflow to follow along with tutorials and save changes to your fork, while staying up to date with any changes made to the `master` tutorial.

#### Step 1
Fork the tutorial repository via the GitHub web user interface.

For example, go to: https://github.com/geohackweek/datasharing
and hit the top right 'Fork' button.

#### Step 2
Clone the forked tutorial to your machine.

In a terminal:
```shell
$ git clone <git_url_from_your_fork>
$ cd datasharing
```

#### Step 3
Add the upstream master so we can stay up to date with any changes made to the main tutorial.

```shell
$ git remote add upstream https://github.com/geohackweek/datasharing.git
```

#### Step 4
Fetch and merge the latest changes from upstream master.

```shell
$ git fetch upstream
$ git merge upstream/master
```

#### Step 5
Checkout a branch to make changes and follow along with the tutorial.

```shell
$ git checkout -b branch_name  
```

#### Step 6
Follow along and make changes. Then commit your changes and push them up to your fork, under your branch.

```shell
$ git commit -am "Make changes"  
$ git push origin branch_name  
```

Now your fork will have your changes backed up to GitHub under your branch.

If additional changes were made to the upstream master tutorial, you can checkout the master branch `$ git checkout master` and repeat step 4 to get the latest content, then checkout a new branch with a different name and follow along from there. 

