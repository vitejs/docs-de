::: info Standard Decorators support
Before Oxc 0.164.0 / Rolldown 1.6.0 / Vite 8.4.6, standard decorators were not supported and this page suggested to use Babel or SWC plugins. Now it is supported and you can remove those plugins.
To transform standard decorators in dev in JS files, make sure to set [`oxc.exclude: []`](/config/shared-options#oxc) like before.