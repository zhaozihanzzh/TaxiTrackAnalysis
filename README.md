# About

华南理工大学 计算机科学与工程学院 2022 数据结构课程设计 出租车轨迹分析

This project is my data structure coursework in school of computer science, SCUT, in 2022. It is about taxi track analysis.

# Build

## Prepare

We use Qt 5.15 with MSVC 2019 on Windows to build the project.

The `taxi_log_2008_by_id` directory comes from `T-drive Taxi Trajectories.zip`. We have removed some invalid coordinates like `(0.0,0.0)` from the original txt files.

You can use my preprocessed json from BeijingRoadMap directory, or prepare yourself according to my coursework report.

Make sure you have initialized submodules used by this repo.

## Preprocess

The preprocessing program TaxiTrackMatch fits taxi coordinates into real roads on the map, generating paths.

You need to replace `"D:/QtDS/BeijingRoadMap/BeijingRoadMap.json"`, `"D:/QtDS/BeijingRoadMap/Junction.json"`, `"D:/QtDS/taxi_log_2008_by_id/%d.txt"` and `"D:/QtDS/TaxiRoadMatch/taxi%d.txt"` in TaxiTrackMatch/LoadRoadMap.cpp with your actual path.

## Main program

The main program of the taxi track analysis is in TaxiTrackMain.

Replace `"D:/QtDS/taxitrack/map1.html"` in TaxiTrackMain/dtwindow.cpp with your path.

Also replace `TAXI_LOG_PATH` and `TAXI_MATCH_PATH` in TaxiTrackMain/main.cpp with your path.

You need to obtain a key from Baidu Map. Replace my (already invalid) api key in TaxiTrackMain/map1.html with your api key.


