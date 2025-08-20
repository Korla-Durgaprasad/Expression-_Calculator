# Smart Parking Lot Management using Linked List

class CarNode:
    """Node representing a car in the parking lot"""
    def __init__(self, car_number):
        self.car_number = car_number
        self.next = None


class ParkingLot:
    def __init__(self, capacity):
        self.capacity = capacity      # total parking slots
        self.size = 0                 # current parked cars
        self.head = None              # head of linked list

    def park_car(self, car_number):
        """Park a car if slots available"""
        if self.size >= self.capacity:
            print(f"Parking Full! Cannot park car {car_number}.")
            return

        new_car = CarNode(car_number)

        if not self.head:
            self.head = new_car
        else:
            # insert at end of linked list
            temp = self.head
            while temp.next:
                temp = temp.next
            temp.next = new_car

        self.size += 1
        print(f"Car {car_number} parked successfully.")

    def exit_car(self, car_number):
        """Remove a car from parking"""
        if not self.head:
            print("Parking is empty!")
            return

        temp = self.head
        prev = None

        # search car in linked list
        while temp and temp.car_number != car_number:
            prev = temp
            temp = temp.next

        if not temp:
            print(f"Car {car_number} not found in parking!")
            return

        # unlink node
        if prev:
            prev.next = temp.next
        else:
            self.head = temp.next

        self.size -= 1
        print(f"Car {car_number} exited successfully.")

    def display_parking(self):
        """Show all parked cars"""
        if not self.head:
            print("Parking lot is empty.")
            return

        temp = self.head
        print("Cars in parking lot:", end=" ")
        while temp:
            print(temp.car_number, end=" -> ")
            temp = temp.next
        print("None")

    def available_slots(self):
        """Show available slots"""
        print(f"Available slots: {self.capacity - self.size}/{self.capacity}")


# ----------- Example Usage -----------

if __name__ == "__main__":
    lot = ParkingLot(3)   # parking lot with 3 slots

    lot.park_car("KA01AB1234")
    lot.park_car("KA02XY5678")
    lot.park_car("KA03ZZ9999")
    lot.park_car("KA04TT2222")  # Overflow check

    lot.display_parking()
    lot.available_slots()

    lot.exit_car("KA02XY5678")
    lot.display_parking()
    lot.available_slots()
