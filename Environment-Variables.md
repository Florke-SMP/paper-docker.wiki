Docker container image allows for use few environment variables that have an effect on running server.

| Variable | Usage |
|----------|-------|
| PAPER_EULA | Must be set to "true" to accept the Minecraft EULA |
| PAPER_RECOMMENDED_JVM_FLAGS | Set "false" to skip appending [Aikar's flags](https://docs.papermc.io/paper/aikars-flags/) |
| PAPER_JVM_FLAGS | Set your own JVM flags |