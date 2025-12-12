# 1. 前沿
在使用 SmartUI 组件开发时往往会涉及到很多对组件样式的修改，通过全局覆盖Class或者使用CSS module局部覆盖都会有些繁琐；不过 SmartUI 提供了丰富的 CSS 变量来辅助我们方便的修改主题，我们为此开发了 ConfigProvider 组件来支持和方便开发者使用。

# 2. 基本使用
简单的 Demo 示例可以参考 [官网 ConfigProvider](https://developer.tuya.com/material/smartui?comId=config-provider)； 

## 2.1. 动态修改颜色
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

## 2.2. 局部修改的组件的主题 `v2.8.0`

在某些场景下我们需要局部应用相反的组件主题时;比如在黑色主题下，希望展示白色的 Dialog 弹框，可以利用 ConfigProvider 组件包裹需要修改主题的组件，利用theme属性`v2.8.0 开始支持`一键修改组件主题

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

# 3. 项目全局使用

## 3.1. 全局修改样式组件
在项目中ConfigProvider组件还可以根据主题去全局设置所有SmartUI的主题样式：  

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

在此文件内初始化好所有全局的主题值，并转化成SmartUI 组件的CSS 变量传入ConfigProvider  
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
此文件内集中处理公共颜色变量到SmartUI组件变量的映射关系， 用到什么组件就改什么组件颜色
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

## 3.1. 全局设置组件主题

### 3.1.1 global.config.ts 配置 darkmode
[darkmode](https://developer.tuya.com/cn/miniapp/develop/miniapp/framework/app/app-json) 属性可以让小程序应用APP的不同主题样式变量；比如我们希望整个项目应用APP的黑色主题，则可以设置 `darkmode: 'dark'`,此时SmartUI的主题样式也会变成深色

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

### ConfigProvider 强制设置主题

但是跟随APP主题会有一些问题，APP的变量是可以用户自定义配置的，部分OEM APP会配置成不管是深色还是浅色主题都是比较偏深色的样式；如果此时有一个浅色的通用面板，并且设置了darkmode属性为`light`实际的SmartUI组件呈现的样式也会是偏深色的，这个时候就可以利用 ConfigProvider 的 theme `v2.8.0 开始支持` 强制设置为浅色主题，其是依据涂鸦APP的浅色主题变量值，强制设置公共颜色变量。  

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


