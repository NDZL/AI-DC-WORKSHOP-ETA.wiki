TOP TO BOTTOM HERE IS THE DEPLETION DIRECTION

BOTTOM UP IS THE WORKSHOP DIRECTION


=========================================================================================
STEP #2 - push results to the UI
CameraXActivity: after result: EntityTrackerAnalyzer.Result ->

                    val localImmutableNonNullDecoder = barcodeDecoder ?: return@EntityTrackerAnalyzer
                    result.getValue(localImmutableNonNullDecoder )?.forEach {;
                        val itbe = it as BarcodeEntity
                        val itbeTrackIDhex = it.hashCode().toUInt().toString(16)

                        Log.i("#TRACKER", "#WORKSHOP entityTrackerAnalyzer output value=" +itbe.value + " symbology=" + itbe.symbology + " label=" + itbe.label +" TrackingID="+itbeTrackIDhex+ " timestamp=" + result.timestamp)

                        if(itbe.value.length>0) {


                            readCounter++
                            val bev = BCEvent(
                                (itbe.boundingBox?.centerX())!!.toFloat(),
                                (itbe.boundingBox?.centerY())!!.toFloat(),
                                viewBinding.overlayView.paintRed,
                                itbe.value.toString(),
                                itbeTrackIDhex,
                                System.currentTimeMillis()
                            )

                            viewBinding.overlayView.clq.push(bev)
                        }

                    }
                    viewBinding.overlayView.invalidate()





STEP #1
=========================================================================================

=========================================================================================


ETA (body + link to camerax lifecycle)


in onResume -102- add eta

            cameraController.setImageAnalysisAnalyzer(
                workerExecutor,
                entityTrackerAnalyzer as ImageAnalysis.Analyzer
            )
            Log.i(TAG, "EntityTrackerAnalyzer has been set successfully.")


(in onResume ) remove debug analyzer block -109-



in private fun initZETA() -101-

                entityTrackerAnalyzer = EntityTrackerAnalyzer(
                    listOf(barcodeDecoder),
                    ImageAnalysis.COORDINATE_SYSTEM_VIEW_REFERENCED,
                    ContextCompat.getMainExecutor(this@CameraXActivity)
                ){ result: EntityTrackerAnalyzer.Result ->
                    val localImmutableNonNullDecoder = barcodeDecoder ?: return@EntityTrackerAnalyzer
                    val bcResult = result.getValue(localImmutableNonNullDecoder)?.firstOrNull()
                    if(bcResult != null) {

                        Log.i(
                            "#TRACKER",
                            "#WORKSHOP entityTrackerAnalyzer output 1st value=" + (bcResult as BarcodeEntity).value + " symbology=" + (bcResult as BarcodeEntity).symbology + " label=" + (bcResult as BarcodeEntity).label + " TrackingID=" + (bcResult as BarcodeEntity).hashCode() + " timestamp=" + result.timestamp
                        )
                    }
                }




in activity -103- uncomment

	lateinit var entityTrackerAnalyzer: EntityTrackerAnalyzer




=========================================================================================
add barcode object

 (in initZETA) -100-

                val decoderFuture = BarcodeDecoder.getBarcodeDecoder(bdSettings, executor)
                barcodeDecoder = decoderFuture.get()

(in onStop ) -106-uncomment dispose


(in onDestroy ) -107-uncomment dispose

 (in initZETA) -108- uncomment to define the barcodeDecoder var


=========================================================================================
add barcode settings -104-  fun initZETA()


        println("AISuite SDK's supported Barcode decoders " + AIVisionSDK.getInstance(applicationContext).getModelArchiveInfo("barcode-localizer"))  //returned data does not currently match supported Symbologies
        val bdSettings = BarcodeDecoder.Settings("barcode-localizer")
        bdSettings.detectorSetting.inferencerOptions.runtimeProcessorOrder = arrayOf(InferencerOptions.DSP, InferencerOptions.CPU, InferencerOptions.GPU)
        bdSettings.detectorSetting.inferencerOptions.defaultDims.height = 640
        bdSettings.detectorSetting.inferencerOptions.defaultDims.width = 640
        bdSettings.DisableAllSymbologies()
        bdSettings.Symbology.CODE128.enable(true)
        bdSettings.Symbology.EAN13.enable(true)
        //        bdSettings.Symbology.EAN8.enable(true)
        //        bdSettings.Symbology.UPCA.enable(true)




add AIDCSDK initialize -105-  fun initZETA()

        AIVisionSDK.getInstance(applicationContext).init()
        println("AISuite SDK v${AIVisionSDK.getInstance(applicationContext).sdkVersion} just init")



=========================================================================================

build.gradle
add  BARCODE MODEL -200-

    implementation("com.zebra.ai.models:barcode-localizer:5.0.2@aar")

build.gradle
add  AIDC SDK -201-


    implementation("com.zebra.ai.vision:AI-Data-Capture-SDK:3.1.10@aar")  //https://zebratech.jfrog.io/ui/native/emc-mvn-ext/com/zebra/ai/vision/AI-Data-Capture-SDK/ is the final GA repo for GA





STEP 0
=========================================================================================
starting with a generic, inline, anonymous analyzer
- 1st exercise: run in debug mode, set a breakpoint at line 137, watch `debugBMP` bitmap live
-  2nd exercise: change image resolution through the Settings activity and appreciate the change in the logcat
   use #WORKSHOP filter





