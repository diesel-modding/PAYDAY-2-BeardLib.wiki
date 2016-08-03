# Description
The main purpose of the MapFramework is to load maps from the `Maps` folder. It searches all the sub directories within the `Maps` folder which is inside the PD2 directory for a `main.xml` file. This xml file should be setup like a normal [module config](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/Module-Config). However primarily for maps, any modules that are used in the module config which contain a RegisterHook function will be called once all the tweak_data classes have been defined in the game.

# Modules of interest
* [ContactModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/ContactModule)
* [LevelModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/LevelModule)
* [NarrativeModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/NarrativeModule)
* [LocalizationModule](https://github.com/GreatBigBushyBeard/PAYDAY-2-BeardLib/wiki/LocalizationModule)

# Example/Template main.xml

```xml
<table>
    <contact id="contact_id" name_id="heist_contact_contact_id" package="packages/contact_hector" assets_gui="guis/mission_briefing/preload_contact_hector"/>
    <Localization directory="Localizations" default="english.txt">
    </Localization>
    <narrative id="narrative_id" name_id="heist_narrative_id" brief_id="narrative_id_briefing" contact="contact_id" briefing_event="Play_bot_watchdogs_new_stage2_01">
        <chain>
            <table level_id="level_id" type_id="heist_type_assault" type="d">
            </table>
        </chain>
        <crimenet_callouts>
            <value_node value="Play_bot_watchdogs_new_stage2_02"/>
        </crimenet_callouts>
        <crimenet_videos>
            <value_node value="cn_branchbank2"/>
        </crimenet_videos>
        <payout>
            <value_node value="22000"/>
            <value_node value="25000"/>
            <value_node value="44000"/>
            <value_node value="66000"/>
            <value_node value="99000"/>
        </payout>
        <contract_cost>
            <value_node value="39000"/>
            <value_node value="78000"/>
            <value_node value="195000"/>
            <value_node value="390000"/>
            <value_node value="500000"/>
        </contract_cost>
        <experience_mul>
            <value_node value="1.2"/>
            <value_node value="1.2"/>
            <value_node value="1.2"/>
            <value_node value="1.5"/>
            <value_node value="2.5"/>
        </experience_mul>
        <min_mission_xp>
            <value_node value="30000"/>
            <value_node value="30000"/>
            <value_node value="30000"/>
            <value_node value="30000"/>
            <value_node value="30000"/>
        </min_mission_xp>
        <max_mission_xp>
            <value_node value="44000"/>
            <value_node value="44000"/>
            <value_node value="44000"/>
            <value_node value="44000"/>
            <value_node value="44000"/>
        </max_mission_xp>
    </narrative>

    <level id="level_id" name_id="heist_level_id" brief_id="level_id_briefing" max_bags="54" ai_group_type="america" briefing_dialog="Play_bot_watchdogs_new_stage2_07" outro_event="Play_plt_watchdogs_stage1_04" ghost_bonus="0.1">
        <include directory="world"> <!-- These are the files that the map uses -->
            <file type="generic_xml" file="nav_manager_data.nav_data"/>
            <file type="generic_xml" file="world.world"/>
            <file type="custom_xml" file="world_sounds.world_sounds"/>
            <file type="generic_xml" file="mission.mission"/>
            <file type="custom_xml" file="cover_data.cover_data"/>
            <file type="custom_xml" file="continents.continents"/>

            <file type="custom_xml" file="world/world.continent"/>
            <file type="generic_xml" file="world/world.mission"/>
        </include>
        <script_data_mods> <!-- This is for adding/replacing script_data files -->
            <mod replacement="scriptdata/objectives.objective" replacement_type="custom_xml" target_path="gamedata/objectives" target_ext="objective"> <!-- this is for adding objectives -->
                <options merge_mode="add"/>
            </mod>
        </script_data_mods>
        <packages> <!-- These are the packages that will be loaded on your level -->
            <value_node value="packages/narr_framing_3"/>
            <value_node value="levels/narratives/e_framing_frame/stage_3/editor_only/editor_only"/>
            <value_node value="levels/narratives/e_framing_frame/stage_3/editor_only/editor_only_init"/>
            <value_node value="levels/narratives/e_framing_frame/stage_3/pc_only/pc_only"/>
            <value_node value="levels/narratives/e_framing_frame/stage_3/pc_only/pc_only_init"/>
            <value_node value="levels/narratives/e_framing_frame/stage_3/backdrop/backdrop"/>
            <value_node value="levels/narratives/e_framing_frame/stage_3/backdrop/backdrop_init"/>
            <value_node value="levels/narratives/e_framing_frame/stage_3/world/world"/>
            <value_node value="levels/narratives/e_framing_frame/stage_3/world/world_init"/>
            <value_node value="levels/narratives/e_framing_frame/stage_3/world"/>
            <value_node value="levels/narratives/e_framing_frame/stage_3/world_init"/>
            <value_node value="levels/narratives/e_framing_frame/stage_3/world_sounds"/>
        </packages>
        <assets> <!-- This will add assets to your level -->
            <asset name="ammo_bag"/>
            <asset name="health_bag"/>
            <asset name="grenade_crate"/>
            <asset name="bodybags_bag"/>
        </assets>
    </level>
</table>
```
