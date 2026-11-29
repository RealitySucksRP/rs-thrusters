# RS Thrusters v0.1.83 — Multi-Framework Retail and Gas Access Edition

**Reality Sucks Scripts · Free full editable source · GTA V Legacy + Enhanced**

Install a cold-gas propulsion upgrade on supported automobiles: hovering, assisted flight and directional exhaust effects. Gameplay handling varies by vehicle and must be tested on your server. The retail bridge supports QBCore, Qbox, ESX, and standalone ox_inventory while retaining administrator-only ACE test commands.

## Quick install

1. Extract resource as **`rs-thrusters`**; verify `fxmanifest.lua` is directly inside.
2. Ensure OneSync is enabled. Start your chosen framework/inventory before `ensure rs-thrusters`.
3. Follow the matching QBCore, Qbox/ox_inventory, or ESX section in [integration/STORE_SETUP.md](integration/STORE_SETUP.md).
4. Add item definitions and both inventory PNG icons, then add items to your chosen public shop's inventory. Example shop prices: **$25,000 kit**, **$2,500 refill** (configure for your server economy).
5. Restart server after modifying framework item lists; buy the item, leave the car, **Use** the kit near a parked networked automobile. After a successful installation, enter the car and press **G** to toggle thrusters.

**Sale item:** `rs_thruster_kit` (RS Thruster Kit). **Optional gas item:** `rs_thruster_refill`. They can be bought by any player when included in an unrestricted shop. On successful use, the server checks the player really owns the item, checks the automobile and distance, consumes one item, saves the upgrade and replicates the installed state. Duplicate installation and failed validation don't charge another item.

**This resource does not add a new physical shop location.** It provides product entries for existing mechanic/vehicle-parts and black-market stores. Optional player-to-shop buyback is now included but DISABLED until actual mechanic/black-market coordinates and payout prices are set in Config.Buyback. Use /rstsellkit and /rstsellrefill at those configured locations; see integration/STORE_SETUP.md.

## Gas economy and player permissions

`config.lua` now has three server-owner-selected gas modes. **Unlimited gas remains the default** and preserves existing unlimited-flight behavior:

```lua
Config.Gas = {
    Mode = 'unlimited', -- 'unlimited', 'refill', 'mixed'
    RefillMinutes = 60, -- at least 60 minutes of ACTIVE use per full cartridge
    UnlimitedAce = 'rs_thrusters.unlimited',
    EmergencyLandingReserve = true,
    EmergencyReserveSeconds = 60, -- additional landing time after regular gas runs out
}
```

- **`unlimited`**: everyone can use thrusters without gas loss; empty saved tanks cannot stop flight.
- **`refill`**: everyone consumes the vehicle's tank when jets fire. Every full cartridge grants 60 minutes of active-use time by default (configurable upward). The tank does **not** drain while idle.
- **`mixed`**: the current driver with the configured ACE gets unlimited gas; all other drivers use the same vehicle's saved refill tank. ACE permissions follow the player, **not** the vehicle. A VIP does not drain or refill the tank automatically.
- Refill purchases and installation remain inventory-based for all frameworks. In `unlimited` mode, cartridges are unnecessary; in `mixed` mode, only refill drivers need them.
- Thruster forces and hover/stunt controls do **not** scale down with gas pressure. Near-empty gas displays a warning; a separately tracked 60-second emergency reserve is available for a controlled landing. When that reserve expires, jets stop.
- The **client's old tank-duration slider is disabled** in metered modes: only the server owner chooses the time. A client cannot make its own tank last longer.

For a mixed VIP setup add to `server.cfg`:

```cfg
add_ace group.thruster_vip rs_thrusters.unlimited allow
add_principal identifier.license:REPLACE_WITH_LICENSE group.thruster_vip
# Optionally: add_ace group.admin rs_thrusters.unlimited allow
```

Use `/rstgas` while driving an upgraded vehicle to see **your server-verified access mode, remaining tank percentage and reserve**. Do not confuse this ACE with `rs_thrusters.test`: regular item installation is open to all players; only administrator test commands require `rs_thrusters.test`.

**Upgrade caution:** Keep your live `data/installs.json`; older vehicle records are supported. Changing gas mode does not reset saved pressure. Players with empty tanks regain flight under unlimited mode, without automatically refilling the stored tank. To refill a vehicle when changing back to refill/mixed, use a purchased cartridge or an authorized ACE test refill.

## ACE-only admin test commands

Normal inventory purchases and installs require **no ACE**. For restricted free test installs, add to `server.cfg`:

```cfg
set rs_thrusters_dev_mode 1
add_ace group.admin rs_thrusters.test allow
```

Then authorized admins seated in a car can run `/rstinstall` or `/rstrefill`. For a public server, leave dev mode disabled unless testing. Never grant `rs_thrusters.test` to all players.

## Controls

- **G:** thrusters on/off. **Space / Xbox A:** ascend. **H:** toggle hover. **F7:** compact flight settings UI.
- **Shift / Xbox R3:** boost. **W/S or RT/LT:** forward/reverse in Helicopter hover. **A/D or left stick:** slide sideways. **Left/Right arrows or right stick:** yaw.
- **Left Ctrl / D-pad Up:** descend in Helicopter hover. **J/K/L:** front flip / right roll / left roll. **Backspace:** cancel stunt and stabilize.
- `/rstdiag`, `/rstnativecheck`, `/rstrollprobe`, `/rstrollprobeleft`: flight diagnostics and optional calibration.

Existing player-customized keybindings can override server defaults. Assisted stunts require clearance and vehicle-dependent physics.

## Compatibility

- FXServer **OneSync** required for server vehicle validation and state replication.
- Flight functionality remains standalone; only shop/item support requires your configured inventory.
- Optional integrations: QBCore, Qbox, ESX, `ox_inventory`, and `ox_target`.
- Qbox supports item registration through `ox_inventory/data/items.lua`; **not** deprecated `qbx_core/shared/items.lua`.
- For ox_lib/ox_inventory installations requiring `require`, follow the dependency instructions from your installed versions; this resource does not bundle them.
- Source code is editable, no escrow; redistribution permissions depend on your license. No standalone redistribution license was included with the supplied source.

## Upgrade safety

**Preserve your live `data/installs.json`** and your customized `config.lua`; the ZIP contains only an empty starter database. Do not restart during airborne flight. This build adds optional server-side buyback and shop integration guidance, not new flight physics; retail and resale integration still require live testing.

For item and shop snippets, image locations, validation and ACE setup: **[integration/STORE_SETUP.md](integration/STORE_SETUP.md)**.
