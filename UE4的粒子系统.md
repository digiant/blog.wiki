ParticleSystem是总的入口和管理器，下面分为N个ParticleLODLevel，内含不同发射器Emitter，还有就是组件列表ParticleModules。内置的组件很多，可以实现很多炫酷效果。

UDistributionVector/UDistributionFloat这种，不要直接在类里加虚函数，不然会内存创建错误。目前是把类成员全改为public，然后通过静态工厂模式导出的。

Source/Runtime/Engine/Materials/HLSLMaterialTranslator.h/line 641 FString GetMaterialShaderCode()
这里获得材质生成的shader
UE_LOG(LogWindows, Error, TEXT("GetMaterialShaderCode: %s"), LazyPrintf.GetResultString());