#implement
def convert_data_1(data):
    return {
        "deviceID": data["deviceID"],
        "deviceType": data["deviceType"],
        "timestamp": data["timestamp"],
        "country": data["location"].split("/")[0],
        "city": data["location"].split("/")[1],
        "area": data["location"].split("/")[2],
        "factory": data["location"].split("/")[3],
        "section": data["location"].split("/")[4],
        "status": data["operationStatus"],
        "temperature": data["temp"]
    }


def convert_data_2(data):
    return {
        "deviceID": data["device"]["id"],
        "deviceType": data["device"]["type"],
        "timestamp": data["timestamp"],
        "country": data["country"],
        "city": data["city"],
        "area": data["area"],
        "factory": data["factory"],
        "section": data["section"],
        "status": data["data"]["status"],
        "temperature": data["data"]["temperature"]
    }
if __name__== "__main__":
    print("program excuted succesfully")
