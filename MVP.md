    import random 
    class Parking:
        def __init__(self):
            """
            Initialize parking lot with total capacity and levels.
            """
            self.total_capacity = 200
            self.levels = {
                0: {"type": "Resident Parking", "capacity": 50, "handicapped_capacity": 2},
                1: {"type": "H. D. A. Parking", "capacity": 50, "handicapped_capacity": 2},
                2: {"type": "Garage Repair/Sales", "capacity": 50, "handicapped_capacity": 0},
                3: {"type": "Garage Repair/Sales", "capacity": 50, "handicapped_capacity": 0}
            }
            self.occupied_spots = {level: [False] * info["capacity"] for level, info in self.levels.items()}
            self.occupied_handicapped_spots = {level: [False] * (info["handicapped_capacity"] * 2) for level, info in self.levels.items() if info["handicapped_capacity"] > 0}
            self.occupied_motorcycle_spots = {level: [False] * info["capacity"] for level, info in self.levels.items()}

        def validate_level(self, level, handicapped=False):
            """
            Check if the given level is valid and supports handicapped parking.

            Args:
                level (int): The level to be validated.
                handicapped (bool, optional): Whether handicapped parking is required. Defaults to False.

            Returns:
                bool: True if the level is valid and supports handicapped parking; False otherwise.
            """
            if level not in self.levels:
                raise ValueError(f"Invalid level {level}.")
            
            if handicapped and self.levels[level]["handicapped_capacity"] == 0:
                print(f"Level {level} does not support handicapped parking.")
                return False
                    
            if handicapped and self.levels[level]["handicapped_capacity"] * 2 > self.levels[level]["capacity"]:
                print(f"Not enough capacity for handicapped parking on level {level}.")
                return False
        
            return True
        
        def validate_spot_number(self, level, spot_number):
            """
            Validate if the provided spot number is valid for the given level.

            Args:
                level (int): The level on which the spot is located.
                spot_number (int): The spot number to be validated.

            Raises:
                ValueError: If the spot number is not valid for the given level.
            """
            if not (0 <= spot_number < self.levels[level]["capacity"]):
                raise ValueError(f"Invalid spot number {spot_number} for {self.levels[level]['type']}.")


        def park_vehicle(self, level, vehicle_type, duration=None, handicapped=False):
            """
            Park a vehicle on the specified level.

            Args:
                level (int): The level on which to park the vehicle.
                vehicle_type (str): The type of the vehicle to be parked.
                duration (str, optional): The duration for parking (e.g., "hourly", "daily", "annual"). Defaults to None.
                handicapped (bool, optional): Whether handicapped parking is required. Defaults to False.
            """
            if not self.validate_level(level, handicapped):
                return
    
            if handicapped:
                return self.park_handicapped(level, vehicle_type)  

            if level == 1:
                return self.park_level_1(vehicle_type, duration)      
            
            self.park_generic(level, vehicle_type)  

        def park_generic(self, level, vehicle_type):
            """
            Generic parking logic for non-level 1.

            Args:
                level (int): The level on which to park the vehicle.
                vehicle_type (str): The type of the vehicle to be parked.
            """
            for i, count in enumerate(self.occupied_motorcycle_spots[level]):
                if vehicle_type == "motorcycle" and count < 2:
                    self.occupied_spots[level][i] += 1
                    self.occupied_motorcycle_spots[level][i] += 1
                    print(f"A {vehicle_type} is parked on {self.levels[level]['type']}, spot {i}")
                    return
                
            for i, occupied in enumerate(self.occupied_spots[level]):
                if not occupied:
                    self.occupied_spots[level][i] = True
                    print(f"A {vehicle_type} is parked on {self.levels[level]['type']}, spot {i}")
                    return
                
            print(f"No available spots on {self.levels[level]['type']} for {vehicle_type}.")

        def park_level_1(self, vehicle_type, duration):
            """
            Park a vehicle in the Hourly and Annual Parking on level 1.

            
            Args:
                vehicle_type (str): The type of the vehicle to be parked.
                duration (str): The duration for parking (e.g., "hourly", "daily", "annual").
            """
            if duration is None:
                raise ValueError("Please specify the parking duration for level 1.")

            hourly_rate = 2.0
            daily_rate = 48.0

            for i, count in enumerate(self.occupied_motorcycle_spots[1]):
                if vehicle_type == "motorcycle" and count < 2:
                    self.occupied_spots[1][i] += 1
                    self.occupied_motorcycle_spots[1][i] += 1
        
                    if duration == "hourly":
                        cost = hourly_rate + (count * 2.5)  # First hour is $2, then $2.5 for each additional hour
                        print(f"A {vehicle_type} (hourly) is parked on {self.levels[1]['type']}, spot {i}. Cost: ${cost:.2f}")
                    elif duration == "daily":
                        print(f"A {vehicle_type} (daily) is parked on {self.levels[1]['type']}, spot {i}. Cost: ${daily_rate}")
                    elif duration == "annual":
                        print(f"A {vehicle_type} (annual) is parked on {self.levels[1]['type']}, spot {i}")
                    else:
                        raise ValueError(f"Invalid duration '{duration}' for parking on level 1")

                    return            
                
            if duration == "annual":
                for i, occupied in enumerate(self.occupied_spots[1][:25]):
                    if not occupied:
                        self.occupied_spots[1][i] = True
                        print(f"A {vehicle_type} (annual) is parked on {self.levels[1]['type']}, spot {i}")
                        return
                print(f"No available annual parking spots on {self.levels[1]['type']} for {vehicle_type}.")

            elif duration == "hourly":
                for i, occupied in enumerate(self.occupied_spots[1][25:]):
                    if not occupied:
                        self.occupied_spots[1][25 + i] = True
                        cost = hourly_rate + (i * 2.5)  # First hour is $2, then $2.5 for each additional hour
                        print(f"A {vehicle_type} (hourly) is parked on {self.levels[1]['type']}, spot {25 + i}. Cost: ${cost:.2f}")
                        return
                print(f"No available hourly parking spots on {self.levels[1]['type']} for {vehicle_type}.")
            
            elif duration == "daily":
                for i, occupied in enumerate(self.occupied_spots[1][25:]):
                    if not occupied:
                        self.occupied_spots[1][25 + i] = True
                        print(f"A {vehicle_type} (daily) is parked on {self.levels[1]['type']}, spot {25 + i}. Cost: ${daily_rate}")
                        return
                print(f"No available daily parking spots on {self.levels[1]['type']} for {vehicle_type}.")

        def park_handicapped(self, level, vehicle_type):
            """
            Park a handicapped vehicle on the specified level.
            
            Args:
                level (int): The level on which to park the handicapped vehicle.
                vehicle_type (str): The type of the handicapped vehicle to be parked.
            """
            if not self.validate_level(level):
                return
            
            if vehicle_type == "motorcycle":
                raise ValueError("Motorcycles cannot park in handicapped spots.")
            
            # Calculate the number of spots needed for a handicapped vehicle
            handicapped_spots_needed = 2

            for i in range(len(self.occupied_handicapped_spots[level]) - handicapped_spots_needed + 1):
                if all(not self.occupied_handicapped_spots[level][j] for j in range(i, i + handicapped_spots_needed)):
                    # Found available handicapped spots
                    for j in range(i, i + handicapped_spots_needed):
                        self.occupied_handicapped_spots[level][j] = True
                    # Handicapped vehicle occupies two normal spots.
                    spot_numbers = " and ".join(str(1 * j) for j in range(i, i + handicapped_spots_needed))
                    print(f"A {vehicle_type} (handicapped) is parked on {self.levels[level]['type']}, spots {spot_numbers}.")
                    return

            # No available handicapped spots
            print(f"No available handicapped spots on {self.levels[level]['type']} for {vehicle_type}.")

        def leave_parking(self, level, spot_number):
            """
            Remove a vehicle from the specified spot on the level.

            Args:
                level (int): The level from which to remove the vehicle.
                spot_number (int): The spot number from which to remove the vehicle.
            """
            if not self.validate_level(level):
                return

            self.validate_spot_number(level, spot_number)

            if self.occupied_motorcycle_spots[level][spot_number] > 0:
                
                # If motorcycles share the spot, randomly choose which one is leaving
                motorcycle_count = self.occupied_motorcycle_spots[level][spot_number]
                motorcycle_to_leave = random.randint(1, motorcycle_count)

                # If motorcycles share the spot, decrement the count
                self.occupied_motorcycle_spots[level][spot_number] -= 1
                print(f"Motorcycle {motorcycle_to_leave} left {self.levels[level]['type']}, spot {spot_number}")

            elif self.occupied_spots[level][spot_number]:
                self.occupied_spots[level][spot_number] = False
                print(f"Vehicle left {self.levels[level]['type']}, spot {spot_number}")

            else:
                print(f"No vehicle at {self.levels[level]['type']}, spot {spot_number}")

    # Example usage:
    parking = Parking()
    parking.park_vehicle(0, "motorcycle")
    parking.park_vehicle(0, "motorcycle")
    parking.park_vehicle(0, "motorcycle")
    parking.park_vehicle(0, "car")
    parking.park_vehicle(1, "bus", duration= "daily")
    parking.park_vehicle(2, "car")
    parking.park_vehicle(0, "motorcycle")
    parking.park_vehicle(1, "motorcycle", duration="hourly")
    parking.park_vehicle(1, "motorcycle", duration="daily")
    parking.park_vehicle(1, "motorcycle", duration="hourly")
    parking.park_vehicle(1, "motorcycle", duration="daily")

    # for testing purposes:

    import time
    time.sleep(2)  # Simulate 2 seconds passing
    parking.leave_parking(1, 0)
    parking.park_vehicle(1, "motorcycle", duration="daily")
    parking.leave_parking(1, 0)