The compiled iOS client framework is a universal binary and must be "trimmed" prior to submission to the App Store:

* Place the following script in your project root directory and name it _trim.sh_ or something similar:

        FRAMEWORK=$1
        echo "Trimming $FRAMEWORK..."
        
        FRAMEWORK_EXECUTABLE_PATH="${BUILT_PRODUCTS_DIR}/${FRAMEWORKS_FOLDER_PATH}/$FRAMEWORK.framework/$FRAMEWORK"
        
        EXTRACTED_ARCHS=()
        
        for ARCH in $ARCHS
        do
            echo "Extracting $ARCH..."
            lipo -extract "$ARCH" "$FRAMEWORK_EXECUTABLE_PATH" -o "$FRAMEWORK_EXECUTABLE_PATH-$ARCH"
            EXTRACTED_ARCHS+=("$FRAMEWORK_EXECUTABLE_PATH-$ARCH")
        done
        
        echo "Merging binaries..."
        lipo -o "$FRAMEWORK_EXECUTABLE_PATH-merged" -create "${EXTRACTED_ARCHS[@]}"
        rm "${EXTRACTED_ARCHS[@]}"
        
        rm "$FRAMEWORK_EXECUTABLE_PATH"
        mv "$FRAMEWORK_EXECUTABLE_PATH-merged" "$FRAMEWORK_EXECUTABLE_PATH"
        
        echo "Done."

* Create a new "Run Script" build phase after the "Embed Frameworks" phase
* Rename the new build phase to "Trim Framework Executables" or similar (optional)
* Invoke the script for each framework you want to trim (e.g. `"${SRCROOT}/trim.sh" HTTPRPC`)