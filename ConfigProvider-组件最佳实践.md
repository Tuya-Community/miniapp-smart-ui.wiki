# 1. 前言
在使用 SmartUI 组件库开发时往往会涉及到组件样式的修改，通过全局覆盖 Class 或者局部 CSS module 覆盖都会有些繁琐；不过 SmartUI 提供了丰富的 CSS 变量来辅助修改主题，为此我们开发了 ConfigProvider 组件提供更方便的修改方式。

# 2. SmartUI 主题默认行为

APP 会注入全局的 CSS 变量到小程序, 通过 `ty.getThemeInfo()` 或者 `usePanelConfig` API 可以获取到当前小程序所有主题变量；  
如下图返回值就是当前 APP 注入的全局 CSS 变量；当 APP 从浅色切换到深色时，再次进入小程序，`ty.getThemeInfo` 返回值也会变化为相应的深色值。    
<img width="788" height="215" alt="image" src="https://github.com/user-attachments/assets/c1ee36ff-57d8-4ab4-a161-053fde9a4ebd" />

开发时可以在任意 CSS 文件内直接使用这些变量：
```index.module.less
.myBox {
  .valueText {
     color: var(--app-B1-N1, rgba(0, 0, 0, 1));
  }
}
```
如果不想跟随 APP 主题变量，希望自定义书写不同主题应用的样式可以用如下方式：
```app.less
// 浅色模式应用
:root {
  .valueText {
     color: black;
  }
  // 深色模式应用
  &[theme='dark'] {
    .valueText {
      color: white;
    }
  }
}
```
而 SmartUI 的主题正是应用了这些全局 APP CSS 变量，所有组件文档透出的 CSS 变量都是未定义的，利用默认值取到 APP 全局变量。  
如下 Button 组件的默认文案颜色，由于 `--button-default-color` 变量未定义，所以文案颜色就是当前 APP 变量 `--app-B1-N1` 的值，这样组件就可以跟随 APP 主题切换了；想覆盖此颜色只需要在任意使用组件的外层定义 `--button-default-color` 变量的值即可
```less
.smart-button--default {
  color: var(--button-default-color, var(--app-B1-N1, rgba(0, 0, 0, 1)));
}
```

但是高度等距离样式是直接定义具体的默认值，不跟随 APP 变量；如下是按钮高度是 48px：
```less
.smart-button{
  height: var(--button-default-height, 48px);
}
```


# 3. 基本使用
简单的 Demo 示例可以参考 [官网 ConfigProvider](https://developer.tuya.com/material/smartui?comId=config-provider)； 

## 3.1. 动态修改颜色
利用 ConfigProvider 组件可以轻松实现 state 状态动态控制组件的样式
```tsx
import React, { useState } from 'react';
import { View } from '@ray-js/ray';
import { Button, ConfigProvider, Switch } from '@ray-js/smart-ui';
import styles from './index.module.less';

export default function Demo() {
  const [themeColor, setThemeColor] = useState('red');

  const handleChangeThemeColor = () => {
    setThemeColor(themeColor === 'red' ? 'blue' : 'red');
  };

  return (
    <View className={styles.container}>
      <ConfigProvider
        themeVars={{
          switchBackgroundColor: themeColor,
        }}
      >
        <Button onClick={handleChangeThemeColor}>修改主题色</Button>
        <Switch />
      </ConfigProvider>
    </View>
  );
}
```

## 3.2. 局部修改组件主题

在某些场景下我们需要局部应用相反的组件主题;比如在黑色主题下，希望展示白色的 Dialog 弹框，可以利用 ConfigProvider 组件包裹需要修改主题的组件，利用 theme`v2.8.0 开始支持` 属性一键修改组件主题，其会在组件外层定义一套基于 涂鸦APP 对应主题的 CSS 变量值。

```tsx
import React from 'react';
import { Button, View } from '@ray-js/ray';
import { ConfigProvider, Dialog, DialogInstance } from '@ray-js/smart-ui';
import styles from './index.module.less';

export default function Demo() {
  const handleAlert = () => {
    DialogInstance.alert({
      selector: '#smart-dialog-home',
      title: '提示',
      message: '这是一个提示',
    });
  };
  return (
    <View className={styles.container}>
      <Button onClick={handleAlert}>显示对话框</Button>
      <ConfigProvider theme="light">
        <Dialog id="smart-dialog-home" />
      </ConfigProvider>
    </View>
  );
}
```

<img width="914" height="246" alt="image" src="https://github.com/user-attachments/assets/2bedfcfe-59e7-4126-ae7b-d068384c880a" />

# 4. 项目全局使用

## 4.1. 全局修改样式组件
在项目中 ConfigProvider 组件还可以根据主题去全局设置所有 SmartUI 组件主题样式：  

书写一个 GlobalThemeProvider 组件 包裹住所有的Page  

* composeLayout.tsx  
```tsx
import React, { Component } from 'react';
import { Provider } from 'react-redux';
import RayErrorCatch from '@ray-js/ray-error-catch';
import { GlobalThemeProvider } from './globalThemeProvider';
import { devices, dpKit } from './devices';
import store from './redux';
import './styles/index.less';

interface Props {
  devInfo: DevInfo;
  extraInfo?: Record<string, any>;
}

interface State {
  devInfo: DevInfo;
}

const composeLayout = (SubComp: React.ComponentType<any>) => {
  return class PanelComponent extends Component<Props, State> {
    async onLaunch(object: any) {
      console.log('=== App onLaunch', object);
      devices.common.init();
      devices.common.onInitialized(device => {
        dpKit.init(device);
      });
    }

    render() {
      const { extraInfo } = this.props;

      return (
        <RayErrorCatch>
          {/* @ts-ignore */}
          <Provider store={store}>
            <GlobalThemeProvider>
              <SubComp extraInfo={extraInfo} {...this.props} />
            </GlobalThemeProvider>
          </Provider>
        </RayErrorCatch>
      );
    }
  };
};

export default composeLayout;
```

在此组件内初始化好所有全局的主题值，并转化成 SmartUI 组件的 CSS 变量传入 ConfigProvider  

* globalThemeProvider.tsx
```tsx
import React, { useEffect, useState } from 'react';
import { ConfigProvider } from '@ray-js/smart-ui';
import Color from 'color';
import { View } from '@ray-js/ray';
import PageSkeleton from '@/components/pageSkeleton';
import getSmartUICompTheme from './smart.ui.config';
import { themeConfig } from './types/theme';

/**
 * 全局主题配置提供者组件
 * 用于在 composeLayout 中统一处理主题配置，无需在每个页面单独包裹
 */
export const GlobalThemeProvider: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const [themeConfig, setThemeConfig] = useState<themeConfig>();

  const getThemeVars = () => {
    const themeConfig = {
      fontColor: '#fff',
      themeColor: '#39A9FF',
      background: '#1E2436',
    };
    const type = 'dark';
    const { fontColor, themeColor, background } = themeConfig;
    ty.setNavigationBarColor({
      backgroundColor: '',
      frontColor: fontColor,
      animation: null,
    });
    const themeConfigData = {
      themeData: {
        fontColor,
        background,
        themeColor,
        borderColor: Color(fontColor).alpha(0.1).string(),
      },
      type,
    };
    setThemeConfig(themeConfigData);
    return themeConfig;
  };

  useEffect(() => {
    getThemeVars();
  }, []);

  // 主题未加载时展示默认骨架屏
  if (!themeConfig) {
    return <PageSkeleton />;
  }

  return (
    <ConfigProvider themeVars={getSmartUICompTheme(themeConfig)}>
      <View style={{ background: themeConfig?.themeData?.background }}>{children}</View>
    </ConfigProvider>
  );
};
```

此文件内集中处理公共颜色变量到 SmartUI 组件变量的映射关系，用到什么组件就改什么组件 CSS 变量  

* smart.ui.config.ts
```tsx
import { ThemeVars } from '@ray-js/smart-ui/es/@types/config-provider/theme-vars';
import { themeConfig } from './types/theme';
export const defaultSmartUICSSVar = {
  pickerBackgroundColor: 'transparent',
  navBarBackgroundColor: 'transparent',
  pickerOptionFontSize: '48rpx',
  toastDefaultWidth: 'fit-content',
  tabbarHeight: '44px',
  tabbarItemMarginBottom: '3px',
  navBarHomeTextColor: '#fff',
  buttonDefaultBackgroundColor: '#fff',
  buttonDefaultColor: '#000',
  switchBackgroundColor: 'rgba(255, 255, 255, 0.1)',
  switchNodeBackgroundColor: '#fff',
  switchOnBackgroundColor: '#39A9FF',
} as Partial<ThemeVars>;
export default function getSmartUICompTheme(config: themeConfig) {
  if (!config) return defaultSmartUICSSVar;
  const {
    fontColor = '#fff',
    themeColor = '#39A9FF',
    background = '#1E2436',
    borderColor = 'rgba(255, 255, 255, 0.1)',
  } = config.themeData;
  return {
    ...defaultSmartUICSSVar,
    navBarHomeTextColor: fontColor,
    buttonDefaultBackgroundColor: fontColor,
    buttonDefaultColor: background,
    switchBackgroundColor: borderColor,
    switchNodeBackgroundColor: fontColor,
    switchOnBackgroundColor: themeColor,
  } as Partial<ThemeVars>;
}
```

* ./types/theme.ts
```ts
export interface themeConfig {
  themeData: {
    fontColor: string;
    background: string;
    themeColor: string;
    borderColor: string;
  };
  type: string;
}
```

## 4.2. 全局设置组件主题

### 4.2.1. global.config.ts 配置 darkmode
[darkmode](https://developer.tuya.com/cn/miniapp/develop/miniapp/framework/app/app-json) 属性可以让小程序应用APP的不同主题样式变量；比如我们希望整个项目应用APP的深色主题，则可以设置 `darkmode: 'dark'`，此时SmartUI的主题样式也会变成深色。

* global.config.ts
```ts
import { GlobalConfig } from '@ray-js/types';

export const tuya = {
  themeLocation: 'theme.json',
  window: {
    backgroundColor: '--app-B1',
    navigationBarTitleText: '',
    navigationBarBackgroundColor: '--app-B2',
    navigationBarTextStyle: '--app-B2-N1',
    custom: true,
  },
  functionalPages: {
    // 设备详情功能页，若未自定义实现设备详情界面，该项为必填配置，不可删除。
    settings: {
      appid: 'tycryc71qaug8at6yt',
      entryCode: 'entrye0n05idydmmfv',
    },
  },
  darkmode: 'dark',
};

const globalConfig: GlobalConfig = {
  basename: '',
};

export default globalConfig;
```

此时所有的 `root[theme='dark']` 内的样式也都会生效
```less
:root {
  &[theme='dark'] {
    --button-default-background-color: red;
  }
}
```

### 4.2.2. ConfigProvider 强制设置主题

APP 的变量是可以用户自定义配置的，部分 OEM APP 会配置成不管是深色还是浅色主题都是比较偏深色的样式。  
如果此时有一个浅色的通用面板，并且设置了 darkmode 属性为 `light`，但是因为 APP 的浅色主题变量也是偏深色所以实际的 SmartUI 组件呈现的样式会是偏深色的，就会与小程序其他部分主题不一致了。  
这个时候就可以利用 ConfigProvider 的 theme`v2.8.0 开始支持` 属性强制设置为浅色主题，其是依据官方的 涂鸦APP 的浅色主题变量值，强制设置公共颜色变量。  

* composeLayout.tsx
```tsx
import React, { Component } from 'react';
import { Provider } from 'react-redux';
import RayErrorCatch from '@ray-js/ray-error-catch';
import { ConfigProvider } from '@ray-js/smart-ui';
import { devices, dpKit } from './devices';
import store from './redux';
import './styles/index.less';

interface Props {
  devInfo: DevInfo;
  extraInfo?: Record<string, any>;
}

interface State {
  devInfo: DevInfo;
}
const composeLayout = (SubComp: React.ComponentType<any>) => {
  return class PanelComponent extends Component<Props, State> {
    async onLaunch(object: any) {
      console.log('=== App onLaunch', object);
      devices.common.init();
      devices.common.onInitialized(device => {
        dpKit.init(device);
      });
    }

    render() {
      const { extraInfo } = this.props;

      return (
        <RayErrorCatch>
          {/* @ts-ignore */}
          <Provider store={store}>
            <ConfigProvider theme="light">
              <SubComp extraInfo={extraInfo} {...this.props} />
            </ConfigProvider>
          </Provider>
        </RayErrorCatch>
      );
    }
  };
};

export default composeLayout;
```

# 5. ConfigProvider theme 变量实际值
* light
```
    --app-B1: rgba(246, 247, 251, 1); // 背景色B1
    --app-B1-N1: rgba(0, 0, 0, 0.9); // 背景色 N1 字体色
    --app-B1-N2: rgba(0, 0, 0, 0.7); // 背景色 N2 字体色
    --app-B1-N3: rgba(0, 0, 0, 0.5); // 背景色 N3 字体色
    --app-B1-N4: rgba(0, 0, 0, 0.3); // 背景色 N4 字体色
    --app-B1-N5: rgba(0, 0, 0, 0.7); // 背景色 N5 字体色
    --app-B1-N6: rgba(0, 0, 0, 0.2); // 背景色 N6 字体色
    --app-B1-N7: rgba(0, 0, 0, 0.1); // 背景色 N7 字体色
    --app-B1-N8: rgba(0, 0, 0, 0.4); // 背景色 N8 字体色
    --app-B1-N9: rgba(0, 0, 0, 0.03); // 背景色 N9 字体色

    --app-B2: rgba(255, 255, 255, 1); // 顶部导航栏B2
    --app-B2-N1: rgba(0, 0, 0, 0.9); // 顶部导航栏 N1 字体色
    --app-B2-N2: rgba(0, 0, 0, 0.7); // 顶部导航栏 N2 字体色
    --app-B2-N3: rgba(0, 0, 0, 0.5); // 顶部导航栏 N3 字体色
    --app-B2-N4: rgba(0, 0, 0, 0.3); // 顶部导航栏 N4 字体色
    --app-B2-N5: rgba(0, 0, 0, 0.7); // 顶部导航栏 N5 字体色
    --app-B2-N6: rgba(0, 0, 0, 0.2); // 顶部导航栏 N6 字体色
    --app-B2-N7: rgba(0, 0, 0, 0.1); // 顶部导航栏 N7 字体色
    --app-B2-N8: rgba(0, 0, 0, 0.4); // 顶部导航栏 N8 字体色
    --app-B2-N9: rgba(0, 0, 0, 0.03); // 顶部导航栏 N9 字体色

    --app-B3: rgba(255, 255, 255, 1); // 卡片B3
    --app-B3-N1: rgba(0, 0, 0, 0.9); // 卡片 N1 字体色
    --app-B3-N2: rgba(0, 0, 0, 0.7); // 卡片 N2 字体色
    --app-B3-N3: rgba(0, 0, 0, 0.5); // 卡片 N3 字体色
    --app-B3-N4: rgba(0, 0, 0, 0.3); // 卡片 N4 字体色
    --app-B3-N5: rgba(0, 0, 0, 0.7); // 卡片 N5 字体色
    --app-B3-N6: rgba(0, 0, 0, 0.2); // 卡片 N6 字体色
    --app-B3-N7: rgba(0, 0, 0, 0.1); // 卡片 N7 字体色
    --app-B3-N8: rgba(0, 0, 0, 0.4); // 卡片 N8 字体色
    --app-B3-N9: rgba(0, 0, 0, 0.03); // 卡片 N9 字体色
    
    --app-B4: rgba(255, 255, 255, 1); // 弹窗B4
    --app-B4-N1: rgba(0, 0, 0, 0.9); // 弹窗 N1 字体色
    --app-B4-N2: rgba(0, 0, 0, 0.7); // 弹窗 N2 字体色
    --app-B4-N3: rgba(0, 0, 0, 0.5); // 弹窗 N3 字体色
    --app-B4-N4: rgba(0, 0, 0, 0.3); // 弹窗 N4 字体色
    --app-B4-N5: rgba(0, 0, 0, 0.7); // 弹窗 N5 字体色
    --app-B4-N6: rgba(0, 0, 0, 0.2); // 弹窗 N6 字体色
    --app-B4-N7: rgba(0, 0, 0, 0.1); // 弹窗 N7 字体色
    --app-B4-N8: rgba(0, 0, 0, 0.4); // 弹窗 N8 字体色
    --app-B4-N9: rgba(0, 0, 0, 0.03); // 弹窗 N9 字体色

    --app-B5: rgba(255, 255, 255, 1); // 底部导航栏B5
    --app-B5-N1: rgba(0, 0, 0, 0.9); // 底部导航栏 N1 字体色
    --app-B5-N2: rgba(0, 0, 0, 0.7); // 底部导航栏 N2 字体色
    --app-B5-N3: rgba(0, 0, 0, 0.5); // 底部导航栏 N3 字体色
    --app-B5-N4: rgba(0, 0, 0, 0.3); // 底部导航栏 N4 字体色
    --app-B5-N5: rgba(0, 0, 0, 0.7); // 底部导航栏 N5 字体色
    --app-B5-N6: rgba(0, 0, 0, 0.2); // 底部导航栏 N6 字体色
    --app-B5-N7: rgba(0, 0, 0, 0.1); // 底部导航栏 N7 字体色
    --app-B5-N8: rgba(0, 0, 0, 0.4); // 底部导航栏 N8 字体色 
    --app-B5-N9: rgba(0, 0, 0, 0.03); // 底部导航栏 N9 字体色

    --app-B6: rgba(255, 255, 255, 1); // 列表B6
    --app-B6-N1: rgba(0, 0, 0, 0.9); // 列表 N1 字体色
    --app-B6-N2: rgba(0, 0, 0, 0.7); // 列表 N2 字体色
    --app-B6-N3: rgba(0, 0, 0, 0.5); // 列表 N3 字体色
    --app-B6-N4: rgba(0, 0, 0, 0.3); // 列表 N4 字体色
    --app-B6-N5: rgba(0, 0, 0, 0.7); // 列表 N5 字体色
    --app-B6-N6: rgba(0, 0, 0, 0.2); // 列表 N6 字体色
    --app-B6-N7: rgba(0, 0, 0, 0.1); // 列表 N7 字体色
    --app-B6-N8: rgba(0, 0, 0, 0.4); // 列表 N8 字体色
    --app-B6-N9: rgba(0, 0, 0, 0.03); // 列表 N9 字体色

    --app-M1-N8: rgba(0, 0, 0, 0.4); // 用于按钮、品牌露出 N8 字体色
    --app-M1-N9: rgba(255, 255, 255, 0.03); // 用于按钮、品牌露出 N9 字体色
    --app-M2-N8: rgba(0, 0, 0, 0.4); // 用于强警告、提示信息 N8 字体色
    --app-M2-N9: rgba(255, 255, 255, 0.03); // 用于强警告、提示信息 N9 字体色
    --app-M3-N8: rgba(0, 0, 0, 0.4); // 用于成功、开关、推荐等 N8 字体色
    --app-M3-N9: rgba(255, 255, 255, 0.03); // 用于成功、开关、推荐等 N9 字体色 
    --app-M4-N8: rgba(0, 0, 0, 0.4); // 用于正向引导、按钮文字、链接等 N8 字体色
    --app-M4-N9: rgba(255, 255, 255, 0.03); // 用于正向引导、按钮文字、链接等 N9 字体色
    --app-M5-N8: rgba(0, 0, 0, 0.4); // 用于轻度警告、提示信息 N8 字体色
    --app-M5-N9: rgba(255, 255, 255, 0.03); // 用于轻度警告、提示信息 N9 字体色

    --smart-ui-overlay: rgba(0, 0, 0, 0.4); // 遮罩层
    --smart-ui-bottom-sheet-dragger-node-background: rgba(0, 0, 0, 0.3); // 底部导航栏背景
    --smart-ui-dialog-background: rgba(255, 255, 255, 1); // 弹窗背景色
    --smart-ui-border-image: linear-gradient(to right, rgba(0, 0, 0, 0), rgba(0, 0, 0, 0.3), rgba(0, 0, 0, 0)); // 边框图片
```

* dark
```
    --app-B1: rgba(0, 0, 0, 1); // 背景色B1
    --app-B1-N1: rgba(255, 255, 255, 1); // 背景色 N1 字体色
    --app-B1-N2: rgba(255, 255, 255, 0.7); // 背景色 N2 字体色 
    --app-B1-N3: rgba(255, 255, 255, 0.5); // 背景色 N3 字体色
    --app-B1-N4: rgba(255, 255, 255, 0.3); // 背景色 N4 字体色
    --app-B1-N5: rgba(255, 255, 255, 0.7); // 背景色 N5 字体色
    --app-B1-N6: rgba(255, 255, 255, 0.2); // 背景色 N6 字体色
    --app-B1-N7: rgba(255, 255, 255, 0.1); // 背景色 N7 字体色
    --app-B1-N8: rgba(0, 0, 0, 0.7); // 背景色 N8 字体色
    --app-B1-N9: rgba(255, 255, 255, 0.1); // 背景色 N9 字体色
    
    --app-B2: rgba(26, 26, 26, 1); // 顶部导航栏B2
    --app-B2-N1: rgba(255, 255, 255, 1); // 顶部导航栏 N1 字体色
    --app-B2-N2: rgba(255, 255, 255, 0.7); // 顶部导航栏 N2 字体色
    --app-B2-N3: rgba(255, 255, 255, 0.5); // 顶部导航栏 N3 字体色
    --app-B2-N4: rgba(255, 255, 255, 0.3); // 顶部导航栏 N4 字体色
    --app-B2-N5: rgba(255, 255, 255, 0.7); // 顶部导航栏 N5 字体色
    --app-B2-N6: rgba(255, 255, 255, 0.2); // 顶部导航栏 N6 字体色
    --app-B2-N7: rgba(255, 255, 255, 0.1); // 顶部导航栏 N7 字体色
    --app-B2-N8: rgba(0, 0, 0, 0.7); // 顶部导航栏 N8 字体色
    --app-B2-N9: rgba(255, 255, 255, 0.1); // 顶部导航栏 N9 字体色
    
    --app-B3: rgba(26, 26, 26, 1); // 卡片B3
    --app-B3-N1: rgba(255, 255, 255, 1); // 卡片 N1 字体色
    --app-B3-N2: rgba(255, 255, 255, 0.7); // 卡片 N2 字体色
    --app-B3-N3: rgba(255, 255, 255, 0.5); // 卡片 N3 字体色
    --app-B3-N4: rgba(255, 255, 255, 0.3); // 卡片 N4 字体色
    --app-B3-N5: rgba(255, 255, 255, 0.7); // 卡片 N5 字体色
    --app-B3-N6: rgba(255, 255, 255, 0.2); // 卡片 N6 字体色
    --app-B3-N7: rgba(255, 255, 255, 0.1); // 卡片 N7 字体色
    --app-B3-N8: rgba(0, 0, 0, 0.7); // 卡片 N8 字体色
    --app-B3-N9: rgba(255, 255, 255, 0.1); // 卡片 N9 字体色
    
    --app-B4: rgba(26, 26, 26, 1); // 弹窗B4
    --app-B4-N1: rgba(255, 255, 255, 1); // 弹窗 N1 字体色
    --app-B4-N2: rgba(255, 255, 255, 0.7); // 弹窗 N2 字体色
    --app-B4-N3: rgba(255, 255, 255, 0.5); // 弹窗 N3 字体色
    --app-B4-N4: rgba(255, 255, 255, 0.3); // 弹窗 N4 字体色
    --app-B4-N5: rgba(255, 255, 255, 0.7); // 弹窗 N5 字体色
    --app-B4-N6: rgba(255, 255, 255, 0.2); // 弹窗 N6 字体色
    --app-B4-N7: rgba(255, 255, 255, 0.1); // 弹窗 N7 字体色
    --app-B4-N8: rgba(0, 0, 0, 0.7); // 弹窗 N8 字体色
    --app-B4-N9: rgba(255, 255, 255, 0.1); // 弹窗 N9 字体色
    
    --app-B5: rgba(26, 26, 26, 1); // 底部导航栏B5
    --app-B5-N1: rgba(255, 255, 255, 1); // 底部导航栏 N1 字体色
    --app-B5-N2: rgba(255, 255, 255, 0.7); // 底部导航栏 N2 字体色
    --app-B5-N3: rgba(255, 255, 255, 0.5); // 底部导航栏 N3 字体色
    --app-B5-N4: rgba(255, 255, 255, 0.3); // 底部导航栏 N4 字体色
    --app-B5-N5: rgba(255, 255, 255, 0.7); // 底部导航栏 N5 字体色
    --app-B5-N6: rgba(255, 255, 255, 0.2); // 底部导航栏 N6 字体色
    --app-B5-N7: rgba(255, 255, 255, 0.1); // 底部导航栏 N7 字体色
    --app-B5-N8: rgba(0, 0, 0, 0.7); // 底部导航栏 N8 字体色
    --app-B5-N9: rgba(255, 255, 255, 0.1); // 底部导航栏 N9 字体色
    
    --app-B6: rgba(25.5, 25.5, 25.5, 1); // 列表B6
    --app-B6-N1: rgba(255, 255, 255, 1); // 列表 N1 字体色
    --app-B6-N2: rgba(255, 255, 255, 0.7); // 列表 N2 字体色
    --app-B6-N3: rgba(255, 255, 255, 0.5); // 列表 N3 字体色
    --app-B6-N4: rgba(255, 255, 255, 0.3); // 列表 N4 字体色
    --app-B6-N5: rgba(255, 255, 255, 0.7); // 列表 N5 字体色
    --app-B6-N6: rgba(255, 255, 255, 0.2); // 列表 N6 字体色
    --app-B6-N7: rgba(255, 255, 255, 0.1); // 列表 N7 字体色
    --app-B6-N8: rgba(0, 0, 0, 0.7); // 列表 N8 字体色
    --app-B6-N9: rgba(255, 255, 255, 0.1); // 列表 N9 字体色
    
    --app-M1-N8: rgba(0, 0, 0, 0.7); // 用于按钮、品牌露出 N8 字体色
    --app-M1-N9: rgba(255, 255, 255, 0.1); // 用于按钮、品牌露出 N9 字体色
    --app-M2-N8: rgba(0, 0, 0, 0.7); // 用于强警告、提示信息 N8 字体色
    --app-M2-N9: rgba(255, 255, 255, 0.1); // 用于强警告、提示信息 N9 字体色
    --app-M3-N8: rgba(0, 0, 0, 0.7);
    --app-M3-N9: rgba(255, 255, 255, 0.1); // 用于成功、开关、推荐等 N9 字体色
    --app-M4-N8: rgba(0, 0, 0, 0.7); // 用于正向引导、按钮文字、链接等 N8 字体色
    --app-M4-N9: rgba(255, 255, 255, 0.1); // 用于正向引导、按钮文字、链接等 N9 字体色
    --app-M5-N8: rgba(0, 0, 0, 0.7); // 用于轻度警告、提示信息 N8 字体色
    --app-M5-N9: rgba(255, 255, 255, 0.1); // 用于轻度警告、提示信息 N9 字体色

    --smart-ui-overlay: rgba(0, 0, 0, 0.7); // 遮罩层
    --smart-ui-bottom-sheet-dragger-node-background: rgba(255, 255, 255, 0.3); // 底部导航栏背景
    --smart-ui-dialog-background: #333; // 弹窗背景色
    --smart-ui-border-image: linear-gradient(to right, rgba(255, 255, 255, 0), rgba(255, 255, 255, 0.3), rgba(255, 255, 255, 0)); // 边框图片
```


