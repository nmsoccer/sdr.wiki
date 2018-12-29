# 使用SDR导出结构体数据

## 接口
在sdr的后期版本中加入了导出数据接口  
* ```int sdr_dump_struct(sdr_data_res_t *pres , char *type_name , char *struct_data , FILE *fp);```  
  * @pres:成功加载的sdr描述符指针  
  * @type_name:将要dump的数据结构名.注意是在xml里定义，而不是生成的.h里的结构名  
  * @struct_data:内存里的结构体起始地址  
  * @fp:dump出的文件句柄
  