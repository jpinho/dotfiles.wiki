A great tool for you never have to think about semantic git commits ever again:
https://www.npmjs.com/package/semantic-git-commit-cli

You can define a  `.sgcrc`  on a per repo basis. I've created a minimalistic config that matches the [general recommendations for Semantic Git Commits](https://www.conventionalcommits.org/en/v1.0.0/#summary) here:

```
{
  "lowercaseTypes": true,
  "scope": true,
  "addScopeSpace": true
}
```

This tool helps a developer, interactively from the terminal to generate semantic commits without having to think twice.
I'm obviously not talking about those intermediary commits you may have (those you squash), this tool is for the commits that matter.

Hope you like it, I'm using this every single day!