# AtuneEnt
https://api.github.com/users/Atune4700-lab/repos?per_page=100" | jq -r '.[] | [.html_url, .name, .description // "", .created_at, .updated_at, (.language // ""), .stargazers_count, .forks_count] | @csv' > repos.csv
