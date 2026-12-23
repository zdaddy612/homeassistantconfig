# homeassistantconfig
Spider Farmer Bridge is required. https://github.com/cobragt2000/spider_farmer_bridge

Download configurations.yaml, helpers.yaml and blueprints/automation/spider_farmer/grow_stage_vpd_panel_humidity.yaml. 

Or append to your existing configuration yaml:

```yaml
homeassistant:
  packages:
    helpers: !include helpers.yaml
```

And append to helpers.yaml

```yaml
input_number:
  grow_tent_vpd_target_min:
    name: VPD Target Min
    min: 0.6
    max: 1.35
    step: 0.05
    mode: slider
    unit_of_measurement: kPa
    device_class: atmospheric_pressure
    initial: .8
  grow_tent_vpd_target_max:
    name: VPD Target Max
    min: .8
    max: 1.5
    step: 0.05
    mode: slider
    unit_of_measurement: kPa
    device_class: atmospheric_pressure
    initial: 1.25
input_select:
  grow_stage:
    name: Grow stage
    options:
      - Germination seedling clone
      - Early veg
      - Late veg
      - Early flower
      - Mid flower
      - Late flower
    initial: Germination seedling clone
```

Home Assistant > Apps > File Editor > upload the two yaml configs if you didn't do the appends, third goes into the blueprints/automation/spider_farmer/ directory. 

Reload config (Home Assistant Settings Quick Reboot.)

Home Assistant Settings > Automations & Scenes > Blueprints tab > click Grow Stage VPD Targets and Panel Humidity Target (Day/Night)

For grow stage selector helper choose grow stage. 

VPD Target Min Helper = Target VPD Min.

VPD Target Max Helper = Target VPD Max.

Air Temp Sensor choose your air temp sensor entity.

Daytime Humidity target entity = Humidity Target Day. This value will only update during your daylight hours.

Night humidity target entity = Humidity Target Night. This value will only update during night hours. 

Set your daytime hours and VPD ranges for each stage. 

Click save.

On the Overview tab in Home Assistant, click edit, add favorite, choose Grow Stage. Save and return to Overview.

From Overview tab you can select Grow Stages, the VPD Min and Max will update then the automation will update the Spider Farmer Card's Environment tab.

# edit 12/23/2026 two additional helpers needed in case HA reboots. 
grow stage will revert if HA reboots. add these two additional helpers. 

```yaml
alias: Grow Stage - Save Backup
description: >-
  Saves the selected grow stage whenever it changes, but only after the startup
  restore has completed so the boot default never overwrites the backup.
triggers:
  - trigger: state
    entity_id: input_select.grow_stage
conditions:
  - condition: state
    entity_id: input_boolean.grow_stage_restored
    state: 'on'
  - condition: template
    value_template: >-
      {{ states('input_select.grow_stage') in
      state_attr('input_select.grow_stage', 'options') }}
actions:
  - action: input_text.set_value
    target:
      entity_id: input_text.grow_stage_backup
    data:
      value: '{{ states(''input_select.grow_stage'') }}'
mode: restart
```

```yaml
alias: Grow Stage - Restore After Reboot
description: >-
  Restores the saved grow stage on Home Assistant start or whenever the startup
  guard is reset by a YAML reload. Keeps backup saving locked until a valid
  saved stage is restored.
triggers:
  - trigger: homeassistant
    event: start
  - trigger: state
    entity_id: input_boolean.grow_stage_restored
    to: 'off'
  - trigger: time_pattern
    minutes: /5
conditions:
  - condition: state
    entity_id: input_boolean.grow_stage_restored
    state: 'off'
actions:
  - wait_template: >-
      {{ states('input_text.grow_stage_backup') in
      state_attr('input_select.grow_stage', 'options') }}
    timeout: '00:05:00'
    continue_on_timeout: false
  - action: input_select.select_option
    target:
      entity_id: input_select.grow_stage
    data:
      option: '{{ states(''input_text.grow_stage_backup'') }}'
  - action: input_boolean.turn_on
    target:
      entity_id: input_boolean.grow_stage_restored
mode: single
```

# note
You can also install the blueprint from Settings > Automations & Scenes > Blueprints > import from url https://community.home-assistant.io/t/humidity-control-based-on-vpd/1040638

You still need to add modify your existing helpers.yaml and configuration.yaml if you install via the link.
