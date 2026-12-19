# 12/19/2026 v1.9.4
- Added Copperhead.
- Added Anaconda Mk II.
- Added journal detection of megaships.
- No longer need to save for auto tune checkbox to take effect.
- Added support for 75% Speed (for future use).
- Disabled oneDNN in OCR routine to try to eliminate oneDNN issues.
- Added locking for OCR.
- Change to startup bat file.
- Make Overlay deletion thread-safe by using dict.pop(key, None).
- Fix false failure when opening Galaxy Map and System Map.
- Fix race conditions causing KeyErrors in Overlay.py loops
- Added reading of player settings file and additional checks/warnings.
- Added Spanish language file.
- Removed less useful keybind warnings.

# 6/13/2026 v1.9.3
- Removed duplicate save all settings buttons.
- Removed test rpy buttons.
- Updated documentation.

- # 6/8/2026 v1.9.2
- Updated packages for Python 3.11.
- Added Supercruise Assist module and status detection (for future use).
- Added additional help pages to github.
- Added 'Online HELP' button to app that takes user to the specific help page.
 
# 5/24/2026 v1.9.1
- Added additional help pages to github.
- Added 'Online HELP' button to app that takes user to the specific help page.

# 5/23/2026 v1.9.0
- Minor update for release.

# 5/23/2026 v1.9.0 b19
- Disengage stays active until disengage check loop is complete.

# 5/17/2026 v1.9.0 b18
- Added throttle dropdown to allow any RPY curve to be edited.
- Deleted RPY rates entry boxes.
- Edit curves button changes selected throttle, not current throttle.

# 5/14/2026 v1.9.0 b17
- Added quick SC disengage, moving key action to detection function.
- Ship moving now always calculates movement error, removing additional checks after the movement.

# 5/11/2026 v1.9.0 b16
- Added auto-tune feature.
- Added Auto-tune RPY checkbox to GUI and ap.json.
- Ship tuning now uses the new combined compass/target detection, allowing tuning greater than 45/30/30 deg for R/P/Y.
- After honking, rotate the ship so that the target is at the top of the compass. When we go past the star, the target will be better aligned.
- Added initial implementation of combined compass and target offset routine which uses both compass and target together to give a better result.
- Added replacement refuel function that provides better control and logging.
- Modified sun avoid to prevent those ships that overshoot the star and pitch down from pitching down if we are not fuel scooping.
- Waypoint Assist now defaults to  station name for OCR if no bookmark index is supplied even when OCR is not the selected bookmark type.
- Perform sun ahead check when starting FSD assist.
- Fixed bug with cvview. Thanks InstaGibb.
- Added additional image checks to OCR.py. Thanks Clippy.
- Added additional checks to Screen.py. Thanks Clippy.
- Added logging of the destination change for a future feature.

# 5/4/2026 v1.9.0 b15
- Adding set throttle log entry.
- Added new ap.json setting 'OPCMobile' to use mobile (light) version of OCR. Thanks Bulli.
- Fix missing hyphen in 'Non-Lethal Weapons'. Thanks Skream.

# 5/2/2026 v1.9.0 b14
- Fixed pitch up to remove the 1.25 multiplier. Thanks Patrick.
- Added 2 sec time delay after setting throttle on surface launch. Thanks Patrick.

# 4/29/2026 v1.9.0 b13
- Breaking Change: Ship PRY rates now stored in float instead of int*10 format. This will require recalibration or manual editing of ships config json file.
- Added Speed0, Speed50, Speed100, SCSpeed0, Speed100 to the ship config to allow each to be tuned.
- Added Set Speed buttons for 0/50/100% for ship tuning.
- Added additional steps to the ship RPY tuning.
- Added Lynx Highliner.

# 4/26/2026 v1.9.0 b12
- Fixed template reload issue. Thanks Patrick.

# 4/25/2026 v1.9.0 b11
- Updated cal doc.
- Quick RPY bug fix.
- Updated readme.
- Included some of Wauxadd's changes (below). Thanks Wauxadd.
- Prevent reload of waypoint file on internal change.
- Reinit OCR on an internal failure.
- Minor change to Status file checking.

# 4/25/2026 v1.9.0 b10
- Changed layout of RPY test buttons.
- Ship RPY now uses the last curve data value instead of defaulting to the default value when after the last curve point.

# 4/19/2026 v1.9.0 b9
- Removed 30 and 45 degree limits from RPY calculation to allow wider range on curves.
- Added 60 deg to default curve.
- Added auto sorting of calibration curves.
- Moved some ship functions to ship control.
- Removed templates that are no longer used (compass and target).
- Removed compass scale and target scale. Not needed with ML.
- Removed calibrate compass.

# 4/12/2026 v1.9.0 b8
- Added a RPY curve editor accessible via 3 new edit buttons under the RPY rates.
- Removed the unused RPY Factor constants and code.
- Updated compass ML model.
- Added some extra logging when checking station names.
- Added extra debug (save input image) for OCR errors. Image saved to ocr_output folder.

# 3/30/2026 v1.9.0 b7
- Fixed some crashes thanks to clippy.
- Fixed issue with loss of target and target occluded at the same time. 

# 3/29/2026 v1.9.0 b6
- Default debug on for new users.
- Added logging of FSS tuning screenshot to debug image folder.
- Added all remaining screen regions into new screen region dictionary to allow user to configure them.
- Improved ML model type selection.
- Enabled ML detection for target occluded.
- Added Kestrel Mk II to data files.
- Fixed ELW Scanning selection not appearing in GUI.
- Updated compass model.

# 2/10/2026 v1.9.0 b5
- Expanded ML for target and compass navpoint.
- Fixed save not working.

# 2/10/2026 v1.9.0 b4
- Added Machine Learning for compass.
- 
# 2/4/2026 v1.9.0 b3
- Improved calibration by adding sub-regions to the calibration tab to allow easier identification of the sub-regions.
- Enable/disable hotkeys now no longer needs a restart.
- Added current station to log when docking.
- Changed detection of colonisation ship.
- Additional OCR replacements.
- Added Squad Carrier to leaving SC code.
- Added cargo test when selling commodities to sell all when cargo is less than sell qty.
- Added button for REPEAT waypoint.
- Added FleetCarrier monitor class.

# 1/4/2026 v1.9.0 b2
- Added load last wp function.
- Added Load Settings button to main form.
- Refactor colonization editor.
- Add Fleet Carrier data to colonization editor.
- Consolidated json reading/writing for ship configs.
- Added Colonization Editor to docs.

# 12/30/2025 v1.9.0 b1
- Added Colonization Tab.

# 12/21/2025 v1.8.0
- Minor update for release.

# 12/6/2025 v1.8.0 b19
- Rewrite of RPY calibration routines.
- RPY movements now uses calibrated sample rates from calibration.
- Updated PaddleOCR to latest version.

# 12/2/2025 v1.8.0 b18
- Added Caspian Explorer.
- Updated readme to include options not on the GUI.

# 11/22/2025 v1.8.0 b17
- Add config parms for FC Leaving Angle and Obital Const Site Angle.
- Added delay for gal map system select to config file.
- Added some additional base types.
- Added more compass debug overlay.
- Reduced compass align multiplier to help PC2 when target is covered by cockpit.
- Increased the margin for P/Y factor reduction.

# 11/8/2025 v1.8.0 b16
- Allow detection of squadron carrier and commodity buy/sell and transfer.

# 11/6/2025 v1.8.0 b15
 - Changed RPY factor calculation.
 - Added automatic factor modification based on overshoot.
 - Simplified saving.
 - Added Plot to Station button to waypoint editor to allow testing of the waypoint bookmark.
 - Disable disengage detection when not in cockpit view.
 - Added Debug_ShowCompassOverlay and Debug_ShowTargetOverlay to config file (not GUI).

# 11/3/2025 v1.8.0 b14
 - Added function to track last EDAP speed command.
 - Added hold > 0 check.
 - Added potential fix for overlay error.
 - Added RPY factors to the ship config file.
 - Added RPY factors to calculate ship movement timings.
 - Better ship config loading.
 - Quicker (but less accurate) target occluded movement.

# 10/25/2025 v1.8.0 b13
 - Updated screenshots for github main page.
 - Added Key class default values to config file for users to tune. Added to Settings tab as well.
 - Added target align tuning values to config file.
 - Increased some delays to improve performance on older computers.

# 10/22/2025 v1.8.0 b12
 - Added sell ALL and buy ALL to the waypoint trader for normal station and FC commodity markets.
 - Added Debug OCR option to enable logging of OCR detection if there are OCR issues.
 - Added Debug Images option to log some images for debug purposes.

# 10/19/2025 v1.8.0 b11
 - In English locale file, changed CONNECTED TO to CONNECTED.
 - Added enable hotkey option (off by default) to help new players with bindings.
 - Disabled target auto calibration (again).
 - More improvements to SC.
 - Enabled overlay for auto calibration.
 - Added time indication for disengage overlay.
 - Added OCR detection for disengage into sco thread.
 - Fixed issue with target scale not being read from save file.
 - Added auto deletion of old log files.
 - Cleared target and compass overlays when moving the ship.
 - Decreased margin for compass align and nav detect is more accurate.

# 10/16/2025 v1.8.0 b10
 - Reduced fallback for gal and sys map.
 - Better detection of Col Ships.
 - Improved sc disengaged image.
 - Improved SC disengage operation.

# 10/12/2025 v1.8.0 b9
 - Added 'ScreenScale' to config as the auto target calibration is now messing with the other template scaling.
 - Moved occluded target code into the target code. This should make occluded state easier to check and test.
 - Changed target regions back to default and increased occluded target filtering.
 - Updated occluded target image to regular target size.
 - Added delay after ship movement in SC assist to allow ship to finish moving. 
 - Added FSD ETA to overlay.
 - Added logging of target offset, before and after for test.
 - Added SC check to interdiction logic. Thanks vasconet.
 - Added nav point correction when target aligned, to zero out any nav point offset errors.
 - When in sc assist and compass is in control, increased the threshold as the compass is less accurate.
 - Added ETA to system to log.

# 10/9/2025 v1.8.0 b8
 - Added Delete All global shopping button.
 - Added Load Construction Commodities button to add construction commodity requirements to global shopping list.
 - Added additional nav_align error checking.
 - Changed sc_assist constants.

# 10/7/2025 v1.8.0 b7
 - Change auto calibration range.
 - Added auto calibrate when first initialising SC instead while in SC.
 - Target align now falls back to compass align automatically to keep on target.
 - Changed target align thresholds.
 - Added wait for removal of mass lock when leaving stations.
 - Added construction requirements logging to 'configs\construction.json' file. Updated when docking with construction site.
 - Fixed bug during auto calibration.
 - Added FOV calculation.
 - Updated calibration docs.
 - Added Type-11 Prospector.

# 9/1/2025 v1.8.0 b6:
 - Updated PaddleOCR.
 - Added screen calibration.

# 9/1/2025 v1.8.0 b5:
 - Updated requirements to remove OCR crash
 - Made fix to Spansh import.
 - Added waypoint editor tab from DankShaman's branch.
 - Fixed error on missing NavRoute.json file.
 - Updated GUI.
 - Added auto calibration (WIP).
 - Improved debug overlay.
 - Improved fallback for ED client window detection.

# 8/19/2025 v1.7.0: General updates.
 - Changed all Parser files to UTF-8 format.
 - Fixed CARTOGRAPHICS detection.
 - Improved key collision reporting.
 - Fixed nav point directly behind us causing ship to roll continually.
 - Added simple OCR detection to Nav Panel tab
 - Reworked internal (right) panel with OCR and debug overlay.
 - Added OCR checks for Gal map and Sys map.
 - Added Debug Overlay option.
 - Fix not selling CMM Composites and any other item with space in name.
 - Improved nav point behind logic.
 - Added new template matching mode with separate H, S and V channel detection.
 - Changed timeout for auto dock.
 - Speed/simplify docking request.
 - Added additional checks when market.json is not available (never been docked at station).
 - Added startup and requirements batch files from Glasses branch.

# 7/28/2025 v1.6.1: Debug_overlay bug.
 - Removed debug_overlay bug.

# 7/28/2025 v1.6.0: Panther Clipper + small improvements.
 - Added quick fix for Robigo issue not selecting the system.
 - Changed logger level on startup to INFO to allow logging of startup info before the user settings are read. Added mostly so we can log the version of EDAP that is started.
 - Updated Russian language file.
 - Moved default ship data from files to EDAP_data.py and included all ships.
 - Deleted unused old config files.
 - Added panther clipper data.
 - Improve disengage check while in a loop.

# 7/3/2025 Stumpii: Small improvements.
 - Added Russian localisation file.
 - Added language selection for OCR.
 - Added localisation to nav panel.
 - Added TCE Integration class.
 - Added OCR to station services screen check.
 - Added fix for Robigo issue not selecting system in gal map.
 - Improved debug for gal map.
 - Separated Station Services and Construction Services because OCR only works for Station Services (Construction Services are not as slow to open).
 - Moved docking cleanup to Nav Panel class.
 - Added OCR test class.
 - Test code for gal map.
 - Prevent gal map being opened twice for no reason.
 - Added region scaling for stations.
 - Added EDNavigationPanel.py for navigation panel code.
 - Disabled build-executable.yml as it always fails.

# 6/1/2025 Stumpii: Bug fix.
 - Removed 'deprecated' warning that does not work in old python versions.

# 5/30/2025 Stumpii: Various minor updates. 
 - Added check for disengage while in target align.
 - Log new file on each startup of EDAP. Store previous runs.
 - Increase scroll up time for buy/sell to make sure at top of list.
 - Attempt to improve status.json file reading that sometimes results in a file error.

# 5/28/2025 Stumpii: Various minor updates.
 - Added cobra-mk5 config file.
 - Added galaxy and system map selection to EDMesg server.
 - Allow more target align tires.
 - Updated waypoints to new format. Removed some no longer required.
 - Renamed capture_region as there was a duplicate.
 - Added debug and improvment to gal map.
 - Changed log message to avoid double timestamp and unnecessary text. Cleans up log file.

# 5/24/2025 Stumpii: Check update crash
 - Fix crash when checking for updates.
 - Updated version.

# 5/20/2025 Stumpii: Waypoints
 - Added new waypoint system. NOTE: This breaks compatibility with the old waypoints, so needs any existing waypoint to be remade.
 - Added EDMesg system.
 - Enabled target occlusion.
 - Added localisation for OCR.
 - A whole slew of other changes. Too many to mention.
 - This has a number of new modules added, so update python modules.

# 4/26/2025 Stumpii: Minor updates.
- Added support for negative sunpitch times.
- Added docking retries to GUI.
- Added better logging for docking and return to nav tab.
- Added reload of templates after calibration.

# 4/8/2025 Stumpii: Added Corsair.
 - Added Corsair to ED_Data and ship config.
 - 
# 3/31/2025 Stumpii: Flags2 bug fix.
 - Added None check for Flags2 giving error when ED is not running.
 - Moved new auto property to the end of the config. Set default value.
 
# 3/30/2025 DopeEx
 - Added DSS Assist mode - activates DSS scanner when changing system with manual jump
 - Added automatic logout to the main menu option when the FSD assist has arrived at the destination and the destination is in space

# 3/30/2025 Stumpii: Minor updates.
 - SCO without OCR, using Status.json
 - Made honk global to prevent premature disabling in fast ships (Dolphin)
 - Added FSD SCO Active flag to status parser.
 - Added time delta and destination data to status parser and simplified general code.
 - Added glide detection for SC Assist to planet surface.

# 3/10/2025 Stumpii: Added System Colonisation Ship support into waypoint system
 - Added System Colonisation Ship support into waypoint system.
 - Updated waypoints doc with new feature.
 - Add compass scaling to test routines.

# 3/9/2025 Stumpii
 - Added logging of key name (key_a) to send log.
 - Modified FSD Jump logic to better handle Braben Tunnels.
 - Changed logging of callbacks to stop assists.
 - Added timestamp to autopilot log.

# 3/8/2025 Stumpii
 - Added button to load TCE (Trade Computer Extension) destination.
 - Added hyperlink to TCE for those that do not know of it.
 - Moved Honk to start when entering a system instead of when leaving to allow commanders to cancel FSD Assist if there is something interesting in the system.
 - Updated requirements text to include Pillow 10.4.

# 3/5/2025 Stumpii
 - Added single waypoint assist feature. A couple of text boxes and checkbox on the debug screen allow you to enter the system name to go to and then check the box to start your travels to that system.
 - Fix to gal map send key that accepts hex values only, not string.
 - Tweak to journal to remove all the if checks when only one type of event may occur at a time.
 - Changed camyaw to cam zoom and added explanation why the shortcut works.
 - Added alt, lat and longitude to status parser for future angle of approach calc.
 - Added NavRouteParser for NavRoute.json files.
 - Added CargoParser for Cargo.json files.
 - Added MarketParser for Market.json files.
 - Added voice messages to assist routines.

# 3/4/205 SumZer0
 - Updated EDKeys.py to add back in the keyboard binding name to the autopilot.log file instead of just the keyboard scancode.  Also handle KeyError exception when dumping bindings to log file

# 3/2/205 Stumpii: Compass update and OCR fix for high CPU
 - Removed the OCR detection of SCO as it was using high CPU. Now it will only use OCR when the disengage template is detected.
 - Lowered discharge threshold so that the discharge template will detect both disengage and sco and use OCR to determine which is active.
 - Added navpoint-behind template and image to detect when nav point is behind us.
 - Added rotate right and yaw right control as nav logic can use both now.
 - Added python 3.9 support to EDKeys update.
 - Added auto activate ED back into EDKeys (was removed in last update).
 - Added CamZoomIn for Gal Map to remove mouse click in the future.
 - Added SCO FSD detection to journal.
 - Added timestamp to status parser.
 - Added log if jumping and not in analysis mode.

# 2/28/2025 DGotshalk/SumZer0
 - Update EDKeys.py
 - Update to EDKeys.py to import the environ module

# 2/1/2025 RatherRude
 - Support all buttons on all keyboard layouts
 - Add hold key, add multiple buttons, add Support for all buttons on all keyboard layouts

# 1/6/2025 Stumpii: Undock from planetary surface
 - Added undocking from planetary surface (i.e. takeoff when not at a docking station). Ship will thrust up, toggle landing gear, rotate roughly 90 deg, boost and SCO out of orbit.
 - Added extra key bindings for undocking.

# 1/6/2025 Stumpii: OCR for SCO detection
 - Added OCR routine.
 - Added SCO active detection using OCR. Detection is performed on a separate thread to prevent the main loop being delayed for processing.
 - Added SCO deactivation is SCO is active and we are low on fuel or high on temperature.
 - Updated requirements for PaddleOCR.
 - Added separate color filter range for SCO text.

# 1/5/2025 Stumpii: Separated target and compass calibration
 - Separated compass from target calibration.
 - Added ship config file that will hold ship data.
 - Moved calibrated screen scaling from resolution file to settings file.
 - Increased range of compass region for the Mandalay.
 - Added additional methods for overlays to add item as rectangle and also to remove overlay items.
 - Updated requirements text file.

# 12/13/2024 Stumpii: Added Cobra Mk V and ship detection
 - Added Cobra Mk V to data file.
 - Fixed defaulting of new AP.json properties on startup.
 - Added AP engine loop delay until GUI started to prevent error logging to listbox too early.
 - Added detection of ship on startup and on journal change.
 - Added warning of no fuel scoop or autopilot on start and on ship change.
 - Added new callback option of log and voice to try to reduce the redundant logging code.
 - Added journal code to return full ship names.
 - Added journal detection of fuel scoop.
 - Added journal modified date detection to avoid reading journal when it has not changed.
 - Added word replacement for some words that are not pronounced correctly by voice engine.

# 11/27/2024 Stumpii: Various minor changes.
 - Fixed minor issue with interdiction timing that would occasionally cause SCO trigger coming out of interdiction.
 - Added detection of other SC drop locations that do not need a request to dock.
 - Get lower case of ship name as journal is inconsistent in places.


# 11/17/2024 Stumpii: Improved launch from planetary base.
 - Updated Mandalay and Python MkII ship turn values.
 - Set voice enable/disable based on loaded setting. Gets rid of the 'Welcome to' speach if voice disabled.
 - Added improved launch from planetary base. Will now head out 90 deg from planet, SC and SCO until out of orbit.
 - Updated status flags.

# 11/10/2024 Stumpii: Various changes.
 - Added SupercruiseDestinationDrop to determine if we drop at signal source and cannot request docking.
 - Only log journal on change, not every request.
 - Removed logging of statusparser.json file timestamp changes.
 - Added Elite Window check.
 - Added option to screen to allow alternate image for testing.
 - Added a couple of screen functions need for OCR.

# 11/3/2024 Stumpii: Added test buttons for ship calibration.
 - Added test buttons for ship calibration.
 - Updated Mandalay.

# 11/2/2024 Stumpii: Added Mandalay.
 - Added Mandalay.

# 10/28/2024 Stumpii: Minor debug additions.
 - Minor debug additions.

# 10/22/2024 Stumpii: Minor updates.
 - Minor updates.

# 10/20/2024 Stumpii: Added logging.
 - To aid debugging, status bar updates are written to the gui log. Also gui log updates are written to the autopilot log.

# 10/13/2024 Stumpii: Fixed FuelScoop detection.
 - Change fuelscoop detection from ModulesInfo.json to the Journal because ModulesInfo.json was not updated by the game enough to be useful.

# 10/6/2024 Stumpii: Various changes:
 - Added status flags and status parser for processing Status.json file.
 - Change interdiction check to check Status.json instead of Journal and image matching.
 - Added interdiction checks when avoiding sun and fuel scooping.
 - Force module into updates by going to the interior panel before undocking.
 - Updated screen region to use the correct monitor.
 - Added code to allow Python 3.9 and maybe earlier to run correctly with a workaround for the changes that use new features.

# 9/30/2024 Stumpii: Various changes:
 - Added ship type and ship size to the journal and ship status.
 - Added ED_data file for constants.
 - Added ModulesInfoParser to detect if fuel scoop is installed. The other parsers will be added as needed.
 - Removed setting speed to 100% when target lost as this happen when target is in front and causes gravity well message.
 - Removed time delay on SC disengage as it was sometimes too slow and overshooting the station.
 - Detection of monitor > 1 and identify which monitor ED is on.

# 9/10/2024 Updated docs and minor fixes.
 - Stumpii: Correction to mouse click.
 - Stumpii: Add hotkey data entry on GUI for Robigo Assist (Pg Up) which is not shown anywhere.
 - Stumpii: Updated docs.

# 8/20/2024 Added debug options to GUI.
 - Stumpii: Added debug/test tab to GUI.
 - Stumpii: Added debug options and log file open to the GUI to make for easier troubleshooting.

# 8/19/2024 Improved calibration and overlay features.
 - Stumpii: Added Floating Test option to the Overlay class to be able to write text anywhere on the screen.
 - Stumpii: Added Clear method to the Overlay class to clear all overlay items.
 - Stumpii: When overlay checkbox unchecked, overlay now clears. The checkbox said restart required, but that does not appear to be the case.
 - Stumpii: Improved text for calibration popup.
 - Stumpii: When performing calibration, the compass and target regions are shown as well as the current and bast matches.
 - Stumpii: Changed regions test function to display all the regions wanted on the Elite client screen.
 - Stumpii: For regions test, the region name is printed within the region box (the reason floating text was added to the Overlay class).

# 8/18/2024 Cleanup - in prep for additional testing changes.
 - Stumpii: Moved most threshold values to Screen_Regions for consisancy throughout the program and match coded and display values.
 - Stumpii: Cleaned up many comments.
 - Stumpii: Moved the one test routine out to its own file. Added more test routines. These are described in the Test_Routines.py file.

# 8/17/2024 New ships and auto focus
 - Stumpii: Added configs for the two new ships (Python Mk2 and Type-8).
 - Stumpii: Added option to refocus Elite client window before each new key press to avoid sending keys to an unwanted window.

# 6/24/2024 Update
 - Stumpii: Added undocking if necessary to start of supercruise assist.
 - Stumpii: Removed speed demands from the nav alignment code. Nav align should just do the alignment, the calling function determine what to do if alignment is successful or not. All but one of the calling routines sets the speed after calling the routine anyway.
 - Stumpii: sc_assist no longer spams 50% speed every iteration of its loop. So pilot is free to control the speed and just let AP do the alignment. Works great for manual 75% throttle at 0:07 from target and when using new SCO in SC.
 - Stumpii: sc_target_align now returns false if the target was found and now is lost and as no other cause was captured, then we went past the target.
 - Stumpii: While in SC, if we fly past the target, keep going for 5 secs, then slow to 50% and turn around using nav_align.

# 6/23/2024 Targetting update
- Stumpii provided change to Nav Offset to include Z axis where Z=+1 for target ahead and Z=-1 for target behind. Use the data to navigate to the target quicker when the target is behind us (pitch up or down depending if target is above/below us).

# 8/6/23 latest mss library causing crash
- if you are seeing:  AttributeError: '_thread._local' object has no attribute 'srcdc'   then you need to downgrade the mss library.  Updated the requirements.txt file accordingly
- pip install mss==8.0.3

# 6/25/2023 Update by EpicStuff
- Made it so that the state of Enable_CV_View is saved to configs/AP.json and loads previously loaded ship config on start.
also autoformatting (removed trailing whitespaces)

# 12/7/2022 Update
- Update to support ED 4.0 menu layout, so this AP works with both Odyssey and Horizon 4.0
- Waypoint processing, after adding System name in Galaxy Map had to add a Mouse click center screen so that keybindings would work when selecting Plot Route icon
- Robigo had to add a setSpeed50 after coming out of FSD in Sothis.  Still some issues with some users where the Robigo loop cannot find Siruis Atmos in the left menu
- No EDAPGui.exe in this update, if there is a demand for it then will make a formal released version

# 05/30/2022 Update
- V1.1.0 Release which includes EDAPGui.exe.  With the binary, one does not need to install all the python packages

# 05/17/2022 Update
- Added hotkey for starting Robigo as defined in config/AP.json file ("HotKey_StartRobigo": "pgup"). Added ability to only do single loop of Robigo run where user will complete and select missions (see config/AP.json "Robigo_Single_Loop": false)
- With single loop set to True, the Robigo Assist will work in Horizons.
  - CMDR would complete and select Missions, set Route to SOTHIS on GalaxyMap and then start the Robigo AP, which will undock, execute the loop and redock and terminate
  - Additional keybindings are required, see autopilot.log for missing keybindings (such as SelectTarget, Supercruise)

# 05/12/2022 Update
- Added a statemachine to Robigo Mines loop.  Will now determine where your ship is at in the loop and start from there.
  You can then stop the Robigo Assist to handle a Interiction and simply restart it to continue with the loop (it will
  pick up where you left off).  No need to start at Robigo Mines.  See docs/Robigo.md for details

# 05/11/2022 Update
- For Waypoints, the completed state is now updated directly in the wp list.  New option to reset the waypoint completion state via button on the GUI.  The idea is to allow picking up where you left off in your waypoint list.  Also, the loading of a waypoint list has been separated from the activation of the waypoint assist.  (DopeEx is fine tuning the Waypoint system)

# 05/09/2022 Update
- Added the Robigo Mines Passenger Mission autopilot.   See docs/Robigo.md for further details

# 05/07/2022 Update
- Major Gui usability improvements
- Add bookmark as station destination option for waypoints
- If not close enough to the station during the first dock attempt, then another short throttle and reattempt docking request
- Fix missing waypoint assist in ap modes
- Add a new version check and discord and changelog links
- This effort brought to you buy DopeEx

# 05/06/2022 Update - Baselined codebase V1.0

# 05/02/2022 Update - thanks CMDRs for providing these updates
- Fix EDkeys.py to null key modifier if using Secondary binding used (see issue #2)
- Fix AP state to account for undocking from Outposts as opposed to Stations

# 04/28/2022 Update
The goal is to show in the overlay all the info that is needed without having to see the gui or have tts enabled.
The following things have been adjusted:
-	ap mode shows the mode in which the ap is currently running
-	ap status shows the same info as the statusline in the gui (align, maneuver, jump etc.)
-	ship status shows continuously the ship status (before partly in ap mode if no ap mode was active)
-	elw scanner shows if an elw was found

Also, the overlay was sometimes very hard to read, so the default font was changed and the option to change the font itself was added in the config.


# 03/07/2022 Update
- Minor update to the ELW image template to help with accuracy of detection
- Updated the AP.json file and added SunBrightThreshold (set to 125) use to detect Sun in front of ship when jumping into a system
- Updated the code to use the SunBrightThreshold configuration item

# 2/26/2022 Update
- Modified Sun low limit threshold to account for star density when close to core of galaxy
- Enlarged region that looks for Sun in support of sun avoidance
- Fixed jump count total on last jump
- Timing tweaks to account for accasional heating around Sun

# 2/24/2022 Update
- Update to Sun avoidance.  The Sun avoidance looks for brightness at the center of the display to go below 5% to know have pitched
  up sufficiently to go over the Sun.  If close to the core of the galaxy, the star density is high and thus the overall brightness
  of the center of the screen is higher so the ship may continue to pitch further up. Adjusted the brightness criteria to account for this.
  Also, if jumping into a non scoopable star, adjusted the brightness threshold to ensure pitching up/over the Sun works.

# 2/23/2022 Update
- Fixed sun avoidance for dark red/non-scoopable stars, will pitch up properly
- Use different screen grab package (mss) which is about 10x faster than ImageGrab.  New requirements.txt file.
  Must perform:  pip install mss
- The disengage popup "PRESS [J] TO DISENGAGE" image now only looks for "TO DISENGAGE" so user can have any key binding
  they want for that function
- Restructure folder.  Subdirectories now includes:  ships/  configs/  and waypoints/
- Fix issue when Saved Games has been moved out of C:
- Add more useful error for unrecognised key
- Add colour to debug images
- Allow for calibrating of larger screens
- Added Journal trap for interdiction, as well image matching from screen
- Waypoint, fixed undocking from Station


# 2/20/2022 Update
## HOWTO's added:
  - HOWTO-Calibration.md
  - HOWTO-RollPitchYaw.md
  - HOWTO-Waypoint.md

## Configurable Settings
  config-AP.json
    - Aded EnableRandomness flag to adjust sleep times
    - OverlayTextEnable flag to show overlay on ED, prototype
    - OverlayTextYOffset the Y location to put overlay (X hardcoded)
    - OverlayTextFontSize allows you to specify size
    - FuelScoopTimeOut how long to wait in fuel scooping before aborting
    - and others

## Autopilot
  - Added Waypoint Assist  (works both in Odyssey and Horisons)
    - Jumps to Systems defined in waypoints.json (or user selected) file
      - Can dock with a station that is defined in the file also (requires X, Y of mouse to select the
        station from the System Map, this too is a little more complex so see separate HowTo)
        - Added GUI Button "Get X, Y Mouse" to help with determining the StationCoord
      - Once docked can perform trades (somewhat complex to setup, will need separate HowTo), Sells first
        then Buys
      - Auto undock to take you to next waypoint system
      - If last line in the waypoint file is "REPEAT", it will loop to top and do it again, forever, otherwise
        Waypoint assist terminates at the end
  - GUI, in statusline, how shows: Distance Jumped, Jumps/Total Jumps, #Refuels, Sec/Jump
  - GUI, added text field for SunPitchUP+Time (in seconds) which adds this number of seconds after
    sun avoidance to continue pitching up.  If your ship heats up easy (like my Cutter), then you will want
    to add a second or two to be pitch away from the Sun
  - While in SC, check for being interdicted, if so take action (submit, booster away), [initial approach]
  - Optimized number of seconds per jump.   Average just under 60 sec/jump, with fuel scooping once in a while at 70 s/j
  - Added Target Occlusion detection.  As you approach the Station it might suddenly show that
    it is behind the Planet.  This will now be detected and repositioning will occurs to go
    around the planet
  - Tuned color ranges for masking the region for better image template matching.  If using anything other
    than default ED HUD color scheme, this AP will not work at all
  - Handled non FGB FOAM star avoidance when jumping into those Systems (for dim red suns),
    so now won't crashed into those
  - Added journal catch to check if game odyssey, capture distance jumped, jumps remaining
  - Added Galaxy and System Map Open for key binding lookup
  - Added total light years traveled for FSD Route Assist and Waypoint Assit
  - Ship configurations provided that contain the values Roll, Pitch, and Yaw for various type ships
    (Only DBX, APSX, Cutter, and Sidewinder tested)

## Update requirements.txt file
  - One new packages is required to be installed, pynput==1.7.6, to support mouse click
