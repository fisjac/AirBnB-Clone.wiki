store = { <br>
  session: {},<br>
  spots: { <br>
    allSpots: {<br>
      [spotId]: {<br>
        spotData,<br>
      },<br>
      optionalOrderedList: [],<br>
    },<br>
    singleSpot: {<br>
      spotData,<br>
      SpotImages: [imagesData],<br>
      Owner: {<br>
        ownerData,<br>
      },<br>
    },<br>
  },<br>
  reviews: {<br>
    spot: {<br>
      [reviewId]: {<br>
        reviewData,<br>
        User: {<br>
          userData,<br>
        },<br>
        ReviewImages: [imagesData],<br>
      },<br>
      optionalOrderedList: [],<br>
    },<br>
    user: {<br>
      [reviewId]: {<br>
        reviewData,<br>
        User: {<br>
          userData,<br>
        },<br>
        Spot: {<br>
          spotData,<br>
        },<br>
        ReviewImages: [imagesData],<br>
      },<br>
      optionalOrderedList: [],<br>
    },<br>
  },<br>
  bookings: {<br>
    user: {<br>
      [bookingId]: {<br>
        bookingData,<br>
        Spot: {<br>
          spotData,<br>
        },<br>
      },<br>
      optionalOrderedList: [],<br>
    },<br>
    spot: {<br>
      [bookingId]: {<br>
        bookingData,<br>
      },<br>
      optionalOrderedList: [],<br>
    },<br>
  },<br>
};