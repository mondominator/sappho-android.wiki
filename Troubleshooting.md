# Troubleshooting

## Connection Problems

### Cannot connect to server

**Symptoms**: Login fails, "Connection failed" error

**Solutions**:

1. **Verify server is running**
   ```bash
   curl http://your-server:3002/api/health
   ```

2. **Check URL format**
   - Include protocol: `http://` or `https://`
   - Include port if non-standard: `:3002`
   - No trailing slash

3. **Network issues**
   - Same WiFi network for local servers
   - Check firewall allows connections
   - Try from a web browser first

### SSL/HTTPS errors

**Solutions**:
- Ensure your SSL certificate is valid
- For self-signed certs, you may need to trust them on your device
- Try HTTP temporarily to isolate the issue

## Playback Issues

### Audio stops unexpectedly

**Cause**: Battery optimization killing the app

**Solutions**:

**Android**:
1. Settings → Apps → Sappho → Battery
2. Select "Unrestricted" or "Don't optimize"

**iOS**:
1. Settings → Sappho → Background App Refresh → On

### No sound

1. Check device volume and mute switch
2. Check audio output (Bluetooth, speaker)
3. Try a different audiobook
4. Restart the app

### Progress not saving

1. Check network connection
2. Wait for progress to sync (happens on pause)
3. Check server logs for errors

## Library Issues

### Books not showing

1. Pull down to refresh
2. Check server has books imported
3. Check API endpoint in server logs

### Missing cover images

1. Clear app cache
2. Check covers exist on server
3. Verify server URL is correct

## App Crashes

### Collect crash info

**Android**:
```bash
adb logcat | grep -i flutter
```

**iOS**:
Check device logs in Console.app

### Common fixes

1. Clear app data and re-login
2. Update to latest version
3. Reinstall the app

## Android Auto Issues

### Not appearing in Android Auto

1. Check app is Android Auto compatible (it is)
2. Go to Android Auto settings → Customize launcher
3. Ensure Sappho is enabled
4. Restart Android Auto

### Playback controls unresponsive

1. Disconnect and reconnect
2. Check phone's Sappho app is running
3. Restart phone

## Performance

### App is slow

1. Clear cache in settings
2. Reduce number of downloaded books
3. Check device storage space
4. Restart the app

### High battery usage

1. Check background activity settings
2. Disable "keep screen on" if enabled
3. Use downloaded content instead of streaming

## Reset App

### Full reset (Android)

1. Settings → Apps → Sappho → Storage
2. Clear Data
3. Reopen app and login again

### Full reset (iOS)

1. Delete the app
2. Reinstall from App Store
3. Login again

## Getting Help

If these solutions don't work:

1. Check [FAQ](FAQ) for common questions
2. Search [GitHub Issues](https://github.com/mondominator/sapphoapp/issues)
3. Open a new issue with:
   - Device and OS version
   - App version
   - Steps to reproduce
   - Error messages/screenshots
