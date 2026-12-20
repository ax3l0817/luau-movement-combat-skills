# Luau Audit Fix Patterns

## 1. Safe RemoteEvent Vector and Cooldown Check

```luau
--!strict
local MAX_DIRECTION_DIFF = 1e-3

local function isFiniteVector3(value: unknown): boolean
	if typeof(value) ~= "Vector3" then
		return false
	end
	local v = value :: Vector3
	return v.X == v.X
		and v.Y == v.Y
		and v.Z == v.Z
		and math.abs(v.X) ~= math.huge
		and math.abs(v.Y) ~= math.huge
		and math.abs(v.Z) ~= math.huge
end

local function readDashDirection(rawDirection: unknown, fallbackLook: Vector3): Vector3
	if not isFiniteVector3(rawDirection) then
		return fallbackLook
	end
	local dir = rawDirection :: Vector3
	local flat = Vector3.new(dir.X, 0, dir.Z)
	if flat.Magnitude < MAX_DIRECTION_DIFF then
		return fallbackLook
	end
	return flat.Unit
end
```

## 2. Interrupt-Safe Dash Cleanup Token

Use a monotonically increasing token per character so a delayed cleanup callback from an earlier dash never cancels a newer dash or leaves constraints behind after a stun.

```luau
--!strict
export type DashState = {
	token: number,
	constraint: LinearVelocity?,
	attachment: Attachment?,
	thread: thread?,
}

local function cancelDash(state: DashState)
	state.token += 1
	if state.thread then
		if coroutine.running() ~= state.thread then
			task.cancel(state.thread)
		end
		state.thread = nil
	end
	if state.constraint then
		state.constraint:Destroy()
		state.constraint = nil
	end
	if state.attachment then
		state.attachment:Destroy()
		state.attachment = nil
	end
end
```
