The engine's save-file dropbox — empty while the engine runs.

On a graceful stop (docker compose stop/down) the engine writes the parked
sessions here as prefix-cache.bin; the next start loads it and deletes it
again. That is how cached conversations survive restarts.

The directory must be owned by UID 65532 (the container's engine user), or
the save write fails. After cloning, run from the project root:

  sudo chown 65532:65532 data
