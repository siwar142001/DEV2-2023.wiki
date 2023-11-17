    from enum import Enum   
    class SpotType(Enum):
        HANDICAPPED = "handicapped"
        NORMAL = "normal"

    class Parking:
        def __init__(self):
            """Initialize parking lot with total capacity, levels, and occupied spots."""
            self.total_capacity = 200
            self.levels = {
                0: {"type": "Hourly Parking", "capacity": 50},
                1: {"type": "Hourly Parking", "capacity": 50},
                2: {"type": "Reserved Parking", "capacity": 50},
            }
            self.occupied_spots = {
                0: {SpotType.HANDICAPPED: [False] * 5, SpotType.NORMAL: [False] * 45},
                1: {SpotType.HANDICAPPED: [False] * 5, SpotType.NORMAL: [False] * 45},
                2: {SpotType.HANDICAPPED: [False] * 8, SpotType.NORMAL: [False] * 60}
            }

        def validate_level(self, level):
            """Check if the given level is valid."""
            if level not in self.levels:
                raise ValueError(f"Invalid level {level}.")
            return True

        def park_vehicle(self, level, vehicle_type, handicapped=False):
            """Park a vehicle on the specified level."""
            if not self.validate_level(level):
                return

            spot_type = SpotType.HANDICAPPED if handicapped else SpotType.NORMAL
            start_index = 1 if handicapped else 6

            for i, occupied in enumerate(self.occupied_spots[level][spot_type][start_index:]):
                if not occupied:
                    self.occupied_spots[level][spot_type][start_index + i] = True
                    print(f"A {vehicle_type} ({spot_type.value}) is parked on level {level}, spot {start_index + i}")
                    return

            print(f"No available {spot_type.value} spots on the level {level} for {vehicle_type}.")

        def leave_parking(self, level, spot_number):
            """Remove a vehicle from the specified spot on the level."""
            if not self.validate_level(level):
                return

            for spot_type, spots in self.occupied_spots[level].items():
                if spot_number < len(spots):
                    self.occupied_spots[level][spot_type][spot_number] = False
                    print(f"Vehicle left level {level}, spot {spot_number} ({spot_type.value})")
                    return
                spot_number -= len(spots)

    # Example usage:
    import time

    parking = Parking()
    parking.park_vehicle(0, "car")
    parking.park_vehicle(1, "motorcycle")
    parking.park_vehicle(0, "car", handicapped=True)

    # for testing purposes:
    time.sleep(2)  # Simulate 2 seconds passing
    parking.leave_parking(2, 1)