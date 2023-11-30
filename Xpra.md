Was running into few issues trying to run `xpra` on my computer, including:

* OpenSSL 3.0's legacy provider failed to load
* libc++abi: terminating due to uncaught exception of type NSException

Fixed the first one by setting an environment variable `CRYPTOGRAPHY_OPENSSL_NO_LEGACY` to `1`.
Fixed the second one by running the following command `sudo xattr -rd com.apple.quarantine /Applications/Xpra.app\n` which essentially removes the quarantine status from the Xpra application, allowing it to run without going through the usual Gatekeeper security checks in macOS. ( Found the workaround here: https://www.cs.utexas.edu/users/novak/xpra.html)