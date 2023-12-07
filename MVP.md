    import random
    import json
    class Parking:
        def __init__(self):
            """
            Initialize parking lot with total capacity and levels.
            """
            self.total_capacity = 200
            self.levels = {
                0: {"type": "Resident Parking", "capacity": 50, "handicapped_capacity": 2},
                1: {"type": "Hourly/ Daily Parking", "capacity": 50, "handicapped_capacity": 2},
                2: {"type": "Garage Repair/Sales", "capacity": 50, "handicapped_capacity": 0},
                3: {"type": "Garage Repair/Sales", "capacity": 50, "handicapped_capacity": 0}
            }
            self.occupied_spots = {level: [False] * info["capacity"] for level, info in self.levels.items()}
            self.occupied_handicapped_spots = {level: [False] * (info["handicapped_capacity"] * 2) for level, info in self.levels.items() if info["handicapped_capacity"] > 0}
            self.occupied_motorcycle_spots = {level: [False] * info["capacity"] for level, info in self.levels.items()}
            self.vehicle_entries = []  # List to store vehicle entries

        def add_to_json(self, filename="vehicle_entries.json"):
            """
            Save the list of vehicle entries to a JSON file.

            Args:
                filename (str, optional): The name of the JSON file. Defaults to "vehicle_entries.json".
            """
            entries_data = {
                "total_capacity": self.total_capacity,
                "levels": self.levels,
                "occupied_spots": self.occupied_spots,
                "occupied_handicapped_spots": self.occupied_handicapped_spots,
                "occupied_motorcycle_spots": self.occupied_motorcycle_spots,
                "vehicle_entries": self.vehicle_entries
            }

            with open(filename, "w") as json_file:
                json.dump(entries_data, json_file)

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
                raise ValueError(f"Level {level} does not support handicapped parking.")

            if handicapped and self.levels[level]["handicapped_capacity"] * 2 > self.levels[level]["capacity"]:
                raise ValueError(f"Not enough capacity for handicapped parking on level {level}.")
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
                return True  # Automatically raises the error if the conditions are not met in the def validate_level.
            if handicapped:
                result = self.park_handicapped(level, vehicle_type)
            elif level == 1:
                result = self.park_level_1(vehicle_type, duration)
            else:
                result =  self.park_other_level(level, vehicle_type)
            
            self.vehicle_entries.append({
                "level": level,
                "vehicle_type": vehicle_type,
                "duration": duration,
                "handicapped": handicapped
            })
            self.add_to_json()

            return  result
        def park_other_level(self, level, vehicle_type):
            """
            Sorting parking lot for non-level 1, and for all kinds of vehicles.

            Args:
                level (int): The level on which to park the vehicle.
                vehicle_type (str): The type of the vehicle to be parked.

            Returns:
                str: A message indicating the result of the parking attempt.
            """
            try:
                for i, count in enumerate(self.occupied_motorcycle_spots[level]):
                    if vehicle_type == "motorcycle" and count < 2:
                        self.occupied_spots[level][i] += 1
                        self.occupied_motorcycle_spots[level][i] += 1
                        return f"A {vehicle_type} is parked on {self.levels[level]['type']}, spot {i}"

                for i, occupied in enumerate(self.occupied_spots[level]):
                    if not occupied:
                        self.occupied_spots[level][i] = True
                        return f"A {vehicle_type} is parked on {self.levels[level]['type']}, spot {i}"

                raise ValueError(f"No available spots on {self.levels[level]['type']} for {vehicle_type}.")
            except ValueError as e:
                return str(e)


        def park_level_1(self, vehicle_type, duration):
            """
            Park a vehicle in the Hourly and Daily Parking on level 1.

            Args:
                vehicle_type (str): The type of the vehicle to be parked.
                duration (str): The duration for parking (e.g., "hourly", "daily").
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
                        return(f"A {vehicle_type} (hourly) is parked on {self.levels[1]['type']}, spot {i}. Cost: ${cost:.2f}")
                    elif duration == "daily":
                        return(f"A {vehicle_type} (daily) is parked on {self.levels[1]['type']}, spot {i}. Cost: ${daily_rate}")
                    else:
                        raise ValueError(f"Invalid duration '{duration}' for parking on level 1")


            if duration == "hourly":
                for i, occupied in enumerate(self.occupied_spots[1][25:]):
                    if not occupied:
                        spot_number = 25 + i
                        self.occupied_spots[1][spot_number] = True
                        cost = hourly_rate + (i * 2.5)  # First hour is $2, then $2.5 for each additional hour
                        return(f"A {vehicle_type} (hourly) is parked on {self.levels[1]['type']}, spot {spot_number}. Cost: ${cost:.2f}")
                        
                raise ValueError(f"No available hourly parking spots on {self.levels[1]['type']} for {vehicle_type}.")

            elif duration == "daily":
                for i, occupied in enumerate(self.occupied_spots[1][25:]):
                    if not occupied:
                        spot_number = 25 + i
                        self.occupied_spots[1][spot_number] = True
                        return(f"A {vehicle_type} (daily) is parked on {self.levels[1]['type']}, spot {spot_number}. Cost: ${daily_rate}")
                        
                raise ValueError(f"No available daily parking spots on {self.levels[1]['type']} for {vehicle_type}.")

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
                    return(f"A {vehicle_type} (handicapped) is parked on {self.levels[level]['type']}, spots {spot_numbers}.")
                    

            # No available handicapped spots
            raise ValueError(f"No available handicapped spots on {self.levels[level]['type']} for {vehicle_type}.")

        def leave_parking(self, level, spot_number):
            """
            Remove a vehicle from the specified spot on the level.

            Args:
                level (int): The level from which to remove the vehicle.
                spot_number (int): The spot number from which to remove the vehicle.
            """
            if not self.validate_level(level):
                return True

            self.validate_spot_number(level, spot_number)

            if self.occupied_motorcycle_spots[level][spot_number] > 0:

                # If motorcycles share the spot, randomly choose which one is leaving
                motorcycle_count = self.occupied_motorcycle_spots[level][spot_number]
                motorcycle_to_leave = random.randint(1, motorcycle_count)

                # If motorcycles share the spot, decrement the count
                self.occupied_motorcycle_spots[level][spot_number] -= 1
                return(f"Motorcycle {motorcycle_to_leave} left {self.levels[level]['type']}, spot {spot_number}")

            elif self.occupied_spots[level][spot_number]:
                self.occupied_spots[level][spot_number] = False
                return(f"Vehicle left {self.levels[level]['type']}, spot {spot_number}")

            else:
                return(f"No vehicle at {self.levels[level]['type']}, spot {spot_number}")


        def remove_vehicle_entry(self, level, spot_number):
            """
            Remove the entry of the vehicle from self.vehicle_entries.

            Args:
                level (int): The level from which the vehicle is leaving.
                spot_number (int): The spot number from which the vehicle is leaving.

            Returns:
                str: A message indicating the removed vehicle.
        """
            for i, entry in enumerate(self.vehicle_entries):
                if entry["level"] == level and entry.get("spot_number", None) == spot_number:
                    removed_vehicle = self.vehicle_entries.pop(i)
                    self.add_to_json()  # Update the JSON file
                    return f"Vehicle removed: {removed_vehicle}"
            return "Vehicle entry not found."



    def main():
        parking_lot = Parking()

        while True:
            print("\n--- Parking System Menu ---")
            print("1. Park Vehicle")
            print("2. Leave Parking")
            print("3. Check Status")
            print("4. Exit")

            choice = input("Enter your choice (1-4): ")

            if choice == "1":
                try:
                    level = int(input("Enter the level to park the vehicle: "))
                    vehicle_type = input("Enter the vehicle type (e.g., car, motorcycle): ")

                    # Ask for duration only if the level is 1
                    duration = None
                    if level == 1:
                        duration = input("Enter the parking duration (hourly, daily): ")

                    # Ask for handicapped only if the level is 0 or 1
                    handicapped = False
                    if level in [0, 1]:
                        handicapped_input = input("Is it a handicapped vehicle? (yes/no): ").lower()
                        handicapped = handicapped_input == "yes"

                    result = parking_lot.park_vehicle(level, vehicle_type, duration, handicapped)
                    print(result)
                except ValueError as e:
                    print(f"Error: {e}")

            elif choice == "2":
                try:
                    level = int(input("Enter the level to leave the parking: "))
                    spot_number = int(input("Enter the spot number to leave: "))
                    result = parking_lot.leave_parking(level, spot_number)
                    print(result)
                except ValueError as e:
                    print(f"Error: {e}")

            elif choice == "3":
                print("\n--- Parking Status ---")
                for level, spots in parking_lot.occupied_spots.items():
                    print(f"Level {level}: {spots.count(True)}/{len(spots)} spots occupied")

            elif choice == "4":
                print("Exiting the Parking System. Goodbye!")
                break

            else:
                print("Invalid choice. Please enter a number between 1 and 4.")

    if __name__ == "__main__":
        main()