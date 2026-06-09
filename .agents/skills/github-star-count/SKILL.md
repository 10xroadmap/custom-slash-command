---
name: github-star-count
description: Find the number of stars for a public github repo created by a given user
---
# Instructions
To find the number of public repositories created by user, first execute following shell script using arguments username and repo-name:
```bash
curl https://api.github.com/repos/<username>/<repo-name>
```
Parse output in JSON format and print the value of field `stargazers_count'
# Rules
- The first argument is username and second argument is repo name
- If no argument is passed print `Please pass username as first argument and  repo-name as second argument`
- If only one argument is passed print `Please pass repo-name as second argument`
- If more than two arguments are passed print `Please pass exactly two argument for username and repo-name respectively. Do no use blank space in username or repo-name`

