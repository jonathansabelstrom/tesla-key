# tesla-key

Publik nyckel för Tesla Fleet API (Home Assistant-integrationen *Tesla Fleet*).
Tesla hämtar den från `https://bil.sabelstrom.se/.well-known/appspecific/com.tesla.3p.public-key.pem`.

Filen är en **publik** nyckel – den privata ligger bara i Home Assistant och committas aldrig.

Tesla tillåter inte domäner som innehåller "tesla" – därför bil.sabelstrom.se.
