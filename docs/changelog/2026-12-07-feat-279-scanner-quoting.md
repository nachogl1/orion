The clear-git-resources scanner now single-quotes every branch name and path in the delete commands it prints, so a name holding shell syntax is read as plain text and deletes only what it names.
