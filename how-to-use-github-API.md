### [Official Website](https://api.github.com) | How to use it, see [Here](https://developer.github.com)

When you enter the `https://api.github.com` in your Browser, you will see the result, just as you saw the following.
```
{
  "current_user_url": "https://api.github.com/user",
  "current_user_authorizations_html_url": "https://github.com/settings/connections/applications{/client_id}",
  "authorizations_url": "https://api.github.com/authorizations",
  "code_search_url": "https://api.github.com/search/code?q={query}{&page,per_page,sort,order}",
  "commit_search_url": "https://api.github.com/search/commits?q={query}{&page,per_page,sort,order}",
  "emails_url": "https://api.github.com/user/emails",
  "emojis_url": "https://api.github.com/emojis",
  "events_url": "https://api.github.com/events",
  "feeds_url": "https://api.github.com/feeds",
  "followers_url": "https://api.github.com/user/followers",
  "following_url": "https://api.github.com/user/following{/target}",
  "gists_url": "https://api.github.com/gists{/gist_id}",
  "hub_url": "https://api.github.com/hub",
  "issue_search_url": "https://api.github.com/search/issues?q={query}{&page,per_page,sort,order}",
  "issues_url": "https://api.github.com/issues",
  "keys_url": "https://api.github.com/user/keys",
  "label_search_url": "https://api.github.com/search/labels?q={query}&repository_id={repository_id}{&page,per_page}",
  "notifications_url": "https://api.github.com/notifications",
  "organization_url": "https://api.github.com/orgs/{org}",
  "organization_repositories_url": "https://api.github.com/orgs/{org}/repos{?type,page,per_page,sort}",
  "organization_teams_url": "https://api.github.com/orgs/{org}/teams",
  "public_gists_url": "https://api.github.com/gists/public",
  "rate_limit_url": "https://api.github.com/rate_limit",
  "repository_url": "https://api.github.com/repos/{owner}/{repo}",
  "repository_search_url": "https://api.github.com/search/repositories?q={query}{&page,per_page,sort,order}",
  "current_user_repositories_url": "https://api.github.com/user/repos{?type,page,per_page,sort}",
  "starred_url": "https://api.github.com/user/starred{/owner}{/repo}",
  "starred_gists_url": "https://api.github.com/gists/starred",
  "user_url": "https://api.github.com/users/{user}",
  "user_organizations_url": "https://api.github.com/user/orgs",
  "user_repositories_url": "https://api.github.com/users/{user}/repos{?type,page,per_page,sort}",
  "user_search_url": "https://api.github.com/search/users?q={query}{&page,per_page,sort,order}"
}
```

### Examples:
#### No. one:
If you want to search a number of repositories of python, you can see the following example:
```
## in the terminal line:
curl -i https://api.gitub.com/search/repositories?q=python
## in your browser, without the "curl -i"
https://api.gitub.com/search/repositories?q=python
```
---

You will get the result like this(a part of the total):
```
{
  "total_count": 1336683,
  "incomplete_results": false,
  "items": [
    {
      "id": 63476337,
      "node_id": "MDEwOlJlcG9zaXRvcnk2MzQ3NjMzNw==",
      "name": "Python",
      "full_name": "TheAlgorithms/Python",
      "private": false,
      "owner": {
        "login": "TheAlgorithms",
        "id": 20487725,
        "node_id": "MDEyOk9yZ2FuaXphdGlvbjIwNDg3NzI1",
        "avatar_url": "https://avatars1.githubusercontent.com/u/20487725?v=4",
        "gravatar_id": "",
        "url": "https://api.github.com/users/TheAlgorithms",
        "html_url": "https://github.com/TheAlgorithms",
        "followers_url": "https://api.github.com/users/TheAlgorithms/followers",
        "following_url": "https://api.github.com/users/TheAlgorithms/following{/other_user}",
        "gists_url": "https://api.github.com/users/TheAlgorithms/gists{/gist_id}",
        "starred_url": "https://api.github.com/users/TheAlgorithms/starred{/owner}{/repo}",
        "subscriptions_url": "https://api.github.com/users/TheAlgorithms/subscriptions",
        "organizations_url": "https://api.github.com/users/TheAlgorithms/orgs",
        "repos_url": "https://api.github.com/users/TheAlgorithms/repos",
        "events_url": "https://api.github.com/users/TheAlgorithms/events{/privacy}",
        "received_events_url": "https://api.github.com/users/TheAlgorithms/received_events",
        "type": "Organization",
        "site_admin": false
      },
      "html_url": "https://github.com/TheAlgorithms/Python",
      "description": "All Algorithms implemented in Python",
      "fork": false,
      "url": "https://api.github.com/repos/TheAlgorithms/Python",
      "forks_url": "https://api.github.com/repos/TheAlgorithms/Python/forks",
      "keys_url": "https://api.github.com/repos/TheAlgorithms/Python/keys{/key_id}",
      "collaborators_url": "https://api.github.com/repos/TheAlgorithms/Python/collaborators{/collaborator}",
      "teams_url": "https://api.github.com/repos/TheAlgorithms/Python/teams",
...
```

### To Be Continued 

 
