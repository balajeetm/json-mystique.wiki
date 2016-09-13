Json Mystique defines a simple interface for simple serialisation and deserialisation of jsons. Its called the convertor interface.

The methods defined by it are as below
 * `<T> T deserialize(String objectString, Class<T> objectType) throws ConvertorException`
   
   De-serialises an input json string into a java POJO defined by the objectType

 * `<T> T deserialize(Object object, Class<T> objectType) throws ConvertorException`
   
   De-serialises an json strinfyable input Java POJO into another java POJO defined by the objectType

 * `<T> T deserialize(InputStream inputStream, Class<T> objectType) throws ConvertorException`
   
   De-serialises an json input stream into a java POJO defined by the objectType

