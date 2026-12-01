# Weather Chat with n8n

A city-to-weather chatbot built by Khinn Yati with n8n and Open-Meteo. Enter a city name to get its current temperature, humidity, and a simple temperature-based message. No AI model is required.

[Project website](https://kykkass.github.io/weather-chat-n8n/) · [GitHub repository](https://github.com/kykkass/weather-chat-n8n)

## Import and run

1. Open n8n and create a new workflow.
2. Use **Import from File** and select `weather-chat.json`.
3. Keep the workflow unpublished while testing. The supplied export is inactive.
4. Open the chat panel and send a city name such as `Bangkok` or `Singapore`.
5. Check the execution output. API availability and ambiguous city names can affect results.

The workflow uses the first matching location. Enter city names rather than full questions. Current weather includes temperature in Celsius, relative humidity, and a weather code. The chat reply displays temperature and humidity.

## Workflow

Chat Trigger → City lookup → City found? → Coordinates → Weather lookup → Temperature conditions → Chat reply.

An unknown city returns a helpful message. Temperatures below 22 °C produce “Chilly”; 22–below 32 °C produce “Nice weather”; 32 °C and above produce “Hot”. These thresholds are project choices, not weather warnings.

## Files

- `weather-chat.json`: corrected importable workflow.
- `weather-chat-original.sanitized.json`: original exported logic for reference. It retains known issues and is not the recommended import.
- `index.html`: static project overview, public project overview.
- `PUBLISHING.md`: deployment instructions.
- `VALIDATION.md`: checks performed and remaining manual tests.

## Corrections from the original

- Read `chatInput`, replacing the nonexistent `chatMessage` field.
- Pass city and weather parameters using query parameter fields.
- Remove Split Out on a scalar chat string and the unnecessary merge branch.
- Remove the self-loop in the 22 °C condition and the always-true empty-string condition.
- Read the city from the trigger when composing replies.
- Add a no-city-result branch before reading coordinates.

## Privacy

Exports contain no API keys or credential references. Original instance/workflow identifiers were removed and webhook identifiers regenerated. No chat transcripts or execution data are included. Do not commit real credentials, `.env` files, or customer data.

This is a public project. GitHub Pages serves the static overview; the workflow runs separately in n8n.

## References

- [n8n](https://docs.n8n.io/)
- [Open-Meteo geocoding](https://open-meteo.com/en/docs/geocoding-api)
- [Open-Meteo weather API](https://open-meteo.com/en/docs)

Review [Open-Meteo licensing and usage terms](https://open-meteo.com/en/terms) before commercial deployment.
