# Crash Diagnosis

When in dev mode please run the following and share the output in the issue.

This will create a debug log archive, Please uppload this to the issue
```bash
crankshaft debuglog
```

This will attempt to run autoapp with more output, please copy and uplaod to the issue.
```bash
export QT_DEBUG_PLUGINS=1
GST_DEBUG=3 /usr/local/bin/autoapp -platform eglfs
```