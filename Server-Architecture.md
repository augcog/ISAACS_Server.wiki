The central server has the following architecture:

operator.py - This is the class that acts as the brains of the operation. It fields most of the service calls made to the server. While it mostly interacts with commands from the VR interface along with housekeeping from the drone client.

drone.py - This is the abstract class that the operator calls to manipulate drones. Subclasses for each drone that we have implemented. Currently, this is just DjiMatrice. Currently, only add_drone has been implemented (with some error checking still needed). Additional functions need to be added.

algorithms.py - This is where we can plug in our custom algorithms to manipulate data and drones.