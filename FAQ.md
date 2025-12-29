# Frequently Asked Questions

## General

### What is Sappho?

Sappho is a mobile app for streaming audiobooks from your own self-hosted server. It's designed for people who want to manage their audiobook library privately.

### Is Sappho free?

Yes, Sappho is completely free and open source.

### Do I need a server?

Yes. Sappho is a client app that connects to a [Sappho server](https://github.com/mondominator/sappho) that you host yourself.

### What platforms are supported?

- Android (5.0+)
- iOS (13.0+)

## Connection Issues

### "Connection failed" error

1. Verify your server is running
2. Check the URL is correct (include `http://` or `https://`)
3. Ensure your device can reach the server (same network for local servers)
4. Try accessing the server in a web browser

### Can't connect to local server

For local network servers:
- Use the server's local IP address (e.g., `http://192.168.1.100:3002`)
- Ensure your phone is on the same WiFi network
- Check your server's firewall settings

### Works on WiFi but not mobile data

Your server may not be accessible from the internet. Options:
- Set up port forwarding on your router
- Use a VPN to your home network
- Use a reverse proxy with a domain

## Playback

### Audio stops when screen locks

Ensure the app has permission to run in the background. Check your device's battery optimization settings.

### Progress not syncing

1. Check your internet connection
2. Try manually refreshing the screen
3. Verify your server is accessible

### Playback is choppy

- Check your network connection speed
- Try downloading the book for offline playback
- Reduce streaming quality in settings

## Library

### Books not appearing

1. Refresh your library (pull down)
2. Check that books are properly imported on your server
3. Verify the audiobook has valid audio files

### Cover images not loading

- Check your server is accessible
- Clear the app cache in settings
- Verify covers exist on your server

## Account

### Forgot password

Password reset is managed through your Sappho server. Contact your server administrator or use the server's web interface.

### Multiple devices

Yes, you can use Sappho on multiple devices with the same account. Progress syncs automatically.

## Android Auto

### Sappho not appearing in Android Auto

1. Ensure you have the latest app version
2. Check Android Auto settings on your phone
3. Restart Android Auto

### Controls not responding

Try disconnecting and reconnecting to Android Auto.

## iOS/CarPlay

### CarPlay support

Basic Now Playing support is available. Full media browsing is coming in a future update.

## Still Need Help?

- Check [Troubleshooting](Troubleshooting) for more solutions
- Search [existing issues](https://github.com/mondominator/sapphoapp/issues)
- Open a new issue if your problem isn't covered
