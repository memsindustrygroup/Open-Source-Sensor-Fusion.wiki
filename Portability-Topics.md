The [Sensor Fusion User Guide](https://github.com/memsindustrygroup/Open-Source-Sensor-Fusion/tree/master/docs/SensorFusionUserGuide.pdf) provides guidance with regard to the process of porting the library from one board to another while using the Freescale toolset and existing template programs found at the [Freescale sensor fusion page](http://www.freescale.com/sensorfusion). But what if you want to use a different RTOS or Processor Expert is not part of your development tool suite?  That's where this page comes into play.

The basic architecture of the fusion library is shown in the figure below.

![High Level Architecture](images/high_level_architecture.png)

Let's start with hardware interfaces.  These were generated using the Freescale Processor Expert (PE) tool.  Currently there are three:

1. I<sup>2</sup>C
2. UART
3. GPIO

Assuming your sensors are I<sup>2</sup>C-based, you have a couple choices with regard to hardware porting approach.  You can manually replicate the PE-generated functions, taking into account your specific toolchain and hardware.  Alternately, you can update tasks.c and mqx_tasks.c to use your own set of drivers.

PE-generated I<sup>2</sup>C interface functions are called from drivers.c.  Those functions utilize the following prototypes.

    typedef uint16_t LDD_TError;           /*!< Error type. */
    typedef uint16_t LDD_I2C_TSize;        /*!< Type specifying the length of the data or buffer. */
    typedef uint16_t LDD_I2C_TAddr;        /*!< Type specifying the address variable */
    typedef void LDD_TDeviceData;          /*!< Pointer to private device structure managed and used by HAL components. */
    typedef uint16_t LDD_I2C_TErrorMask;   /*!< Type specifying the error mask type. */
    typedef void LDD_TData;                /*!< General pointer to data. */

    /*! Type specifying generate the stop condition  */
    typedef enum {
        LDD_I2C_NO_SEND_STOP,                /*!< Do not send stop signal */
        LDD_I2C_SEND_STOP                    /*!< Send stop signal */
    } LDD_I2C_TSendStop;
    /*! Type specifying the I2C state of BUS. */
    typedef enum {
        LDD_I2C_BUSY,                        /*!< The bus is busy */
        LDD_I2C_IDLE                         /*!< The bus is idle */
    } LDD_I2C_TBusState;

    LDD_TError I2C_SelectSlaveDevice(LDD_TDeviceData *DeviceDataPtr, LDD_I2C_TAddrType AddrType, LDD_I2C_TAddr Addr);
    LDD_TError I2C_MasterSendBlock(LDD_TDeviceData *DeviceDataPtr, LDD_TData *BufferPtr, LDD_I2C_TSize Size, LDD_I2C_TSendStop SendStop);
    LDD_TError I2C_GetError(LDD_TDeviceData *DeviceDataPtr, LDD_I2C_TErrorMask *ErrorMaskPtr);
    LDD_TError I2C_CheckBus(LDD_TDeviceData *DeviceDataPtr, LDD_I2C_TBusState *BusStatePtr);

**This page is still under construction**
