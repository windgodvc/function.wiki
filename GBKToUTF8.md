```c++
//编码格式转化函数
int GBKToUTF8(std::string & gbkStr, const char* toCode, const char* fromCode)
{
	iconv_t iconvH;
	iconvH = iconv_open(fromCode, toCode);
if (iconvH == 0)
{
		return -1;
	}
const char* strChar = gbkStr.c_str();
	const char** pin = &strChar;
	size_t strLength = gbkStr.length();
	char* outbuf = (char*) malloc(strLength*4);
	char* pBuff = outbuf;
memset( outbuf, 0, strLength*4);
	size_t outLength = strLength*4;
if (-1 == iconv(iconvH, pin, &strLength, &outbuf, &outLength))
	{
		iconv_close(iconvH);
		return -1;
	}
gbkStr = pBuff;
	iconv_close(iconvH);
return 0;
}

Demo
std::string str1 = "播放背景音乐";
GBKToUTF8(str1,"GB2312","UTF-8");
Auto test = Label::Create();
Test->setString(str1); // Done

```