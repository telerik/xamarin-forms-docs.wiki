# I need to make a change that will be released as soon as possible
1. Pull latest changes in **fixes** branch.
1. Create a new branch based on **fixes**.
1. Implement the changes.
1. Make sure the changes does not break the [build](http://bpcvsx01:8080/view/Xamarin/job/Help_Xamarin_Test/).
1. Create a pull request. Make sure the base branch is **fixes**.
1. Ping someone to review your pull request.
1. After approving, merge the pull request.
1. Delete your branch. It is already merged and no longer needed.
1. Merge **fixes** into **development**.

# I need to create articles that will be released with next major release
1. Pull latest changes in **development** branch.
1. Create a new branch based on **development**.
1. Implement the changes.
1. Make sure the changes does not break the [build](http://bpcvsx01:8080/view/Xamarin/job/Help_Xamarin_Test/).
1. Create a pull request. Make sure the base branch is **development**.
1. Ping someone to review your pull request.
1. After approving, merge the pull request.
1. Delete your branch. It is already merged and no longer needed.