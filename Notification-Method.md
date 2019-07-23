When you construct the DFMiniMp3 instance in your sketch, you must provide a class that will be called when notifications happen that you may want to respond to.  The example sketches provide simple implementations that you can build from.

This class you provide can be named anything that doesn't conflict with any other name in your sketch and included libraries, and the name used below and in the example sketches are just a suggestions.  

All member must be static methods as there is no instance of this class created.

# Members:  
### static void OnError(uint16_t errorCode)  
This will be called if an error occurred.  

_errorCode_  - The code returned will be one of the following.  
    DfMp3_Error_Busy = 1 -  (see chip documentation)  Usually the media was not found.  
    DfMp3_Error_Sleeping = 2 -  (see chip documentation)  The chip is in sleep mode.  
    DfMp3_Error_SerialWrongStack = 3 -  (see chip documentation)  
    DfMp3_Error_CheckSumNotMatch = 4 -  (see chip documentation)  Communications error on the hardware level.  Check wiring and GND connections.  
    DfMp3_Error_FileIndexOut = 5 -  (see chip documentation)  File index out of bounds.  
    DfMp3_Error_FileMismatch = 6 -  (see chip documentation)  Can not find file.  
    DfMp3_Error_Advertise = 7 -  (see chip documentation)  In advertisement.  
    DfMp3_Error_RxTimeout - An expected response from the device timed out while waiting.  Check wiring.  
    DfMp3_Error_PacketSize - The packet received from the device is the incorrect size.  
    DfMp3_Error_PacketHeader - The packet received from the device had an incorrect header.  
    DfMp3_Error_PacketChecksum - The packet received from the device had an incorrect checksum.  
    DfMp3_Error_General - Inconclusive problem happened.  

### static void OnPlayFinished(uint16_t track)  
A track has finished playing.  There are cases where this will get called more than once for the same track.  If you are using a repeating mode or random play, you will receive only one between the tracks and a double when it stops.  If you play a single track, you should get called twice, one for the finish of the track, and another for the finish of the command.  This is a nuance of the chip.  
_track_ - The track number of the track that finished.  

### static void OnCardOnline(uint16_t code)  
The flash memory card media is online and ready for use.  
_code_ -  (refer to the chip documentation)  

### static void OnUsbOnline(uint16_t code)  
The attached USB media is online and ready for use.  
_code_ -  (refer to the chip documentation)  

### static void OnCardInserted(uint16_t code)  
The flash memory card media was inserted.  
_code_ -  (refer to the chip documentation)  

### static void OnUsbInserted(uint16_t code)  
The attached USB media was inserted.  
_code_ -  (refer to the chip documentation)  

### static void OnCardRemoved(uint16_t code)  
The flash memory card media was removed.  
_code_ -  (refer to the chip documentation)  

### static void OnUsbRemoved(uint16_t code)  
The attached USB media was removed.  
_code_ -  (refer to the chip documentation)  
