# Cloud: Google Analytics

`knodeo get --from google-analytics`

## Prerequisites

### Set up a Service Account in Google



### Convert Your P12 file to a PEM file

``` sh
openssl pkcs12 -in key.p12 -nocerts -passin pass:notasecret -nodes -out key.pem
```



## Configuration
```
cloud:
  google_analytics:
    service_email: "{your-service-email}@developer.gserviceaccount.com"
    pem_path: "_workshop/pem/{pemfilename}.pem"
    profiles: ["ga:{profileid}"]
    start_date: "yesterday"
    end_date: "today"
    dimensions: [
      "ga:userType"
      "ga:date"
      "ga:country"
      "ga:metro"
      "ga:fullReferrer"
      "ga:deviceCategory"
      "ga:hostname"
    ]
    metrics: [
      "ga:users"
      "ga:newUsers"
      "ga:sessions"
      "ga:bounceRate"
      "ga:avgSessionDuration"
      "ga:uniquePageviews"
      "ga:users"
      "ga:newUsers"
      "ga:avgTimeOnPage"
    ]    
    datafile_pattern: ""
    data_path: "_data/google-analytics"
    output_formats: ["csv","xlsx"]
```

## Data


## Gotchas

* There is a limit of 7 dimensions and 10 metrics
* Not all dimensions are compatible with all metrics -- check with Google's Analytics API explorer to see what you can mix and match