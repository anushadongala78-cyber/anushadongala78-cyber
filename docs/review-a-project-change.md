# Review a project change

Start with the pull request description, then inspect the Files changed tab. Check which input, output, or operator decision the change affects. On the branch, run python -B -m unittest discover -v and repeat the project’s example. Compare the output with the expected fixture or with the same command on main.

For a validation change, check both a valid input and the invalid boundary case. For a documentation change, run the commands or follow the links it adds. Record the command, result, and anything the reviewer could not reproduce.
