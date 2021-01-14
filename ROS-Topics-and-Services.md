|topic| description| request| response|
|------|-----------|--------|--------------------------------------------|
|`isaacs_server/all_drones_available`| Provides all drones available|N/A|success: True,<br /> message: "Successfully sent all available drones to VR",<br /> drones_available: {"id": id, "name": name, "type": type, "topics": topics, "services": services}|
|`isaacs_server/upload_mission`|Calls the upload mission service on the specified drone|drone_id| TODO|
|`isaacs_server/set_speed`|Calls the set speed service|drone_id| TODO|
|`isaacs_server/control_drone`| Commands the drone to do something|control_task: start_mission or pause_mission or resume_mission or land_drone or fly_home| TODO|
|`isaacs_server/query_topics`|Gets available topics at the specified id |id: 0 generic, non 0 specific device|all_topics:[{"name", "type"}, ...], |
|`isaacs_server/register_drone`| Registers a new drone|"drone_name", "drone_type"|"success": True, <br/> "drone_id", <br/> "message": "Drone registered"|

TODO