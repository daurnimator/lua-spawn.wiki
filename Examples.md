```lua
local unix = require "unix"
local posix_spawn = require "spawn.posix"

local read, write, pid do
	local file_actions = posix_spawn.new_file_actions()
	local attr = posix_spawn.new_attr()
	local stdout, stdin
	read, stdout = unix.fpipe("e")
	stdin, write = unix.fpipe("e")
	file_actions:adddup2(unix.fileno(stdin), 0)
	file_actions:addclose(unix.fileno(stdin))
	file_actions:adddup2(unix.fileno(stdout), 1)
	file_actions:addclose(unix.fileno(stdout))
	file_actions:adddup2(1, 2)
	pid = assert(posix_spawn.spawnp("cat", file_actions, attr, {"cat"}, nil))
	stdin:close()
	stdout:close()
end
assert(write:write("foo"))
assert(write:flush())
print(read:read(3))
write:close()
print(unix.waitpid(pid))
```
