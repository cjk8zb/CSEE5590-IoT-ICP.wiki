## Objective

Gain a basic understanding of Node-Red by creating a flow, and connecting nodes/services.

## Logic

- **&RightArrow; Timestamp** The flow is started manually by triggering the input.
	- **&VerticalLine; Weather API &VerticalLine;** The Open Weather Map node loads the current weather.
		- **Debug &RightArrow;** The message payload is outputted to the debug window.
		- **Text &RightArrow;** The weather description is outputted to the dashboard.
		- **&VerticalLine; Create Message &VerticalLine;** The description is transformed to the desired output.
			- **Twitter &RightArrow;** The message is outputted to twitter as a tweet.
			- **Gmail &RightArrow;** The message is sent via gmail to an email address.

## Screenshots

1. **Flow:** The visual representation of the above logic.

	![Flow](Images/ICP4/Flow.png)
	
2. **Create Message:** Re-assign the `msg.payload` by concatenating the `msg.payload.description` with some helpful text. 

	![Function Node](Images/ICP4/FunctionNode.png)

	```js
	// Tweets must have hashtags and emojis, or you're doing it wrong.
	msg.payload = "#KCWeather " + msg.payload.description + "!!!☀️🔥💦"
	return msg;
	```

5. **Twitter Node:** The Twitter node must be configured with keys and tokens from a twitter developer account.

	![Twitter Node](Images/ICP4/TwitterNode.png)
	
4. **Email Node:** Google two-step verification allows for app specific passwords.

	![Email Node](Images/ICP4/EmailNode.png)

3. **Text Node:** The value format uses [handlebars](https://handlebarsjs.com) style templating.

	![Text Node](Images/ICP4/TextNode.png)

6. **Dashboard:** The text node results are available in a automatically generated dashboard.

	![Dashboard.png](Images/ICP4/Dashboard.png)

## References

- [OpenWeatherMap Weather API](https://openweathermap.org/api)
- [Node-RED Documentation](https://nodered.org/docs/)
- [Twitter Developer Platform](https://developer.twitter.com/)
- [Google Account Security Settings](https://myaccount.google.com/security)
