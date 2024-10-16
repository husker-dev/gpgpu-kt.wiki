```kotlin
import com.huskerdev.gpkt.GPSyncApi
import kotlin.random.Random


fun main(){

    // Get default api and default device
    val device = GPSyncApi.getDefault().defaultDevice

    // Print some info about devcie
    println("Device: ${device.name}")
    
    // Create computing context
    val context = device.createContext()
    
    // Compile the program
    val program = context.compile("""
        extern float[] array1, array2, result;
        
        void main(int i){
            result[i] = array1 * array2;
        }
    """.trimIndent())

    // Generate some random data
    val random1 = FloatArray(100_000) { Random.nextFloat() }
    val random2 = FloatArray(100_000) { Random.nextFloat() }
    
    // Wrap generated random data to GPU
    val array1 = context.wrapFloats(random1)
    val array2 = context.wrapFloats(random2)

    // Allocate result memory to GPU
    val result = context.allocFloats(100_000)

    // Execute the program with memory mapping
    program.execute(
        100_000,
        "array1" to array1,
        "array2" to array2,
        "result" to result
    )
    
    // Print the result
    println("First 10 elements:")
    println(result.read(10).toList())
}

```