# homeassistantconfig
Spider Farmer Bridge is required. https://github.com/cobragt2000/spider_farmer_bridge

Download configurations.yaml, helpers.yaml and blueprints/automation/spider_farmer/grow_stage_vpd_panel_humidity.yaml. 

Home Assistant > Apps > File Editor > upload/append the two yaml configs to root, third goes into the blueprints/automation/spider_farmer/ directory. 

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

# note
You can also install the blueprint from Settings > Automations & Scenes > Blueprints > import from url https://raw.githubusercontent.com/zdaddy612/homeassistantconfig/refs/heads/main/blueprints/automation/spider_farmer/grow_stage_vpd_panel_humidity.yaml

You still need to add modify your existing helpers.yaml and configuration.yaml if you install via the link.
