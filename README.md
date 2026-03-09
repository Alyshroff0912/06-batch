# 06-batch
Data Engineering Zoomcamp week 6 - batch
## Question 1 ##
  Spark version 
      
    import pyspark
    from pyspark.sql import SparkSession
    spark = SparkSession.builder \
        .master("local[*]") \
        .appName('test') \
        .getOrCreate()

    print(f"Spark version: {spark.version}")

## Question 2 ##
			What is the average size of the Parquet (ending with .parquet extension) Files that were created (in MB)? Select the answer which most closely matches.
			        df_yellow \
			            .repartition(4) \
			            .write.parquet('homework/', mode='overwrite')
            

## Question 3 ##
				How many taxi trips were there on the 15th of November?
				    df_yellow_count_records = spark.sql("""
							    SELECT 
							        count (VendorID)
							    FROM
							        yellow
							    where tpep_pickup_datetime >= '2025-11-15 00:00:00'
							    and tpep_pickup_datetime < '2025-11-16 00:00:00'
				    """)
				    df_yellow_count_records.show()
## Question 4 ##
					What is the length of the longest trip in the dataset in hours?
						df_yellow_count_records = spark.sql("""
					SELECT 
					    count (VendorID)
					FROM
					    yellow
					where tpep_pickup_datetime >= '2025-11-15 00:00:00'
					and tpep_pickup_datetime < '2025-11-16 00:00:00'
					""")
					df_yellow_count_records.show()
## Question 5 ## 
Spark's User Interface which shows the application's dashboard runs on which local port?
localhost:4040
		
## Question 6 ## 
Using the zone lookup data and the Yellow November 2025 data, what is the name of the LEAST frequent pickup location Zone?
		
			import requests
			import os
			# Download the file
			url = "https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv"
			output_path = "C:/Users/Alysia Liao/06-batch/code/homework/taxi_zone_lookup.csv"
			
			response = requests.get(url)
			with open(output_path, "wb") as f:
			    f.write(response.content)
			
			print("Download complete!")
			
			# Now read with Spark
			df_taxi_lookup = spark.read.csv(output_path,header=True)
			df_taxi_lookup.printSchema()
			
			df_taxi_lookup.show(5)
			df_trip_data = df_yellow.join(df_taxi_lookup,df_yellow.PULocationID ==  df_taxi_lookup.LocationID,"left") 
			df_trip_data.show()
			df_trip_data.printSchema()
