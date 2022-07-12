Welcome to the DontWreckMyHouse wiki!

DataAccessLayer:
   * HostRepository (interface)
   * HostFileRepository (class) 
       * implements HostRepository
   * GuestRepository (interface)
   * GuestFileRepository (class) 
       * implements HostRepository
   * ReservationRepository (interface)
   * ReservationsFileRepository (class) 
       * implements HostRepository

DomainLayer:
   * Service (has-a HostService, ReservationService, GuestService)
   * HostService
   * ReservationService
   * GuestService
   * Result

ModelLayer:
   * Guest
   * Admin
   * Host
   * Reservation

UI:
   * TextIO
   * ConsoleIO
   * View
   * Controller