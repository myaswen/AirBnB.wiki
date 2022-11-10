```JS
store = {
  session: {},
  spots: {
    allSpots: {
      [spotId]: {
        spotData
      }
    },
    singleSpot: {
      spotData
    },
  },
  bookings: {
    user: {
      [bookingId]: {
        bookingData
      }
    }
  }
};
```