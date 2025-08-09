{
  "name": "GitHub Integration Test",
  "description": "Tests GitHub connection by cloning a repo",
  "version": "1.0.0",
  "run": [
    {
      "method": "git.clone",
      "params": {
        "repo": "https://github.com/octocat/Hello-World",
        "target": "C:\\Leo\\MindSparked\\github-test"
      }
    }
  ]
}
