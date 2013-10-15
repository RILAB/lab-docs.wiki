
## Max Number of Command Line Arguments

The maximum number of arguments in any command is 131072. If you are
getting errors from bash saying you have too many arguments, try and
specify the maximum number of arguments as 131072. For example, in
removing a bunch of files:

	$ find -name "[name_of_file].*" | xargs -n131072 rm

This command will remove all files that match the pattern
`[name_of_file].*`. `*` is a wildcard character. The `-name` is
different from `[name_of_file]` and should not be substituted!
