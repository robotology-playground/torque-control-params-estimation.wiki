### Joint configuration WholeBodyInterface
- **SRC**
In `codyco-superbuild/libraries/yarpWholeBodyInterface/app/robots/`**NAME_ROBOT**`/yarpWholeBodyInterface.ini`

- **BUILD**
In `codyco-superbuild/build/install/share/codyco/robots/`**NAME_ROBOT**`/yarpWholeBodyInterface.ini`

### WBI Configuration
- **SRC**
This is placed in 
`codyco-superbuild/main/WBIToolbox/libraries/wbInterface/conf/wholeBodyInterfaceToolbox/wholeBodyInterfaceToolbox.ini`
- **BUILD**
`codyco-superbuild/build/install/share/codyco/contexts/wholeBodyInterfaceToolbox/wholeBodyInterfaceToolbox.ini`

and you can read:
```
robot          icubGazeboSim
localName      simulink
worldRefFrame  root_link
robot_fixed    true
wbi_id_list    JOINT_FRICTION
wbi_config_file yarpWholeBodyInterface.ini
```