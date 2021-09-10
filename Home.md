Welcome to the logUtils wiki!
一、项目背景
提供在windows平台下打开日志文件，写入日志并关闭的功能文件。运行后会在LOG_DIR指定的文件夹下生成日志文件。

二、文件常量和函数说明
1、logUtils.cpp.h中常量说明

常量名称	        作用
LOG_DIR	        设置日志存储文件夹名称, 目前为../OCR_log
DEBUG_ERROR	错误日志标识
DEBUG_WARING	警告日志标识
DEBUG_INFO	日志信息标识
DEBUG_DEBUG	DEBUG模式标识
DEBUG_LEVEL	控制当前项目打印的最高debug级别

2、logUtils.cpp中函数说明
函数名称	                                函数功能
tm * getCurrentTime()	                返回当前时间对象指针
void get_hour_time()	                获取日志文件名称,截止到小时
void get_min_time()	                获取日志文件名称,截止到分钟
void get_sec_time()	                获取日志文件名称,截止到秒
void get_curr_sec_time()	        获取当前时间，截至到秒（日志每行记录前面需打印）
void writeLog(string log)	        在日志文件中写入log内容
void debug(int level, string log)	在日志文件中写入debug级别+当前时间+log内内容
                                        注：第一个参数传入-1时，不打印debug级别

三、对外提供的接口和使用说明
1、需加入项目的文件：logUtils.h、logUtils.cpp

2、使用时需加的头文件和命名空间：
#include <iostream>
#include <fstream>
#include <string>
#include "logUtils.h"
using namespace std;

3、接口用法示例

