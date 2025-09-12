# WEEK-3
The final output with notifications and alerts and it is going to be alert those people who will be sufferd already about this drought conditions , thank you .
def main():
    print("="*60)
    print(f"[{datetime.now():%Y-%m-%d %H:%M}] Risk for {CITY}, {COUNTRY}")
    print("-"*60)

    forecasts = fetch_weather()["list"][:8]
    temps = [f["main"]["temp"] for f in forecasts]
    hums  = [f["main"]["humidity"] for f in forecasts]
    rain  = [f.get("rain", {}).get("3h", 0) for f in forecasts]

    avg_temp, avg_hum, total_rain = sum(temps)/len(temps), sum(hums)/len(hums), sum(rain)
    risk, score = compute_risk(avg_temp, avg_hum, total_rain)

    print(f"Temp: {avg_temp:.1f}°C | Hum: {avg_hum:.0f}% | Rain: {total_rain:.1f}mm")
    print(f"Risk Score: {score:.2f} → LEVEL: {risk}")

    if risk != "LOW":
        msg = (f"🚨 WATER ALERT {risk}\n"
               f"{CITY}: {avg_temp:.1f}°C, {avg_hum:.0f}%, {total_rain:.1f}mm")
        send_sms_alert(msg)

    print("="*60)

if __name__ == "__main__":
    main()
