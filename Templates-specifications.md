```
**DynamicGlobe**: {

    minimum: {
       latitude, longitude
    },
    optional: {
       timestamp, value, category, label
    }
}

**GraphsGlobe**: {

    minimum:{
        from: {
            latitude, longitude
        },
        to: {
            latitude, longitude
        }
    },
    optional: {
        timestamp, value, fromLabel, toLabel, category
    }
}

**CountriesGlobe**: {

    minimum: {
        countrycode, value
    },
    optional: {
        category, label
    }

}

**PointsGlobe**: {

    minimum: {
        latitude, longitude, label
    },
    optional: {
        value, category
    }
}

**SpikesGlobe**: {

    minimum: {
        latitude, longitude, value
    },
    optional:{
        label, category
    }
}
```