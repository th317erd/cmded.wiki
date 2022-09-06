# namespace `CMDed`



#### <a name="function-CMDed"></a>function `CMDed`(`entryMethod`: `((context: RunnerContext) => Promise<boolean>` | `boolean)`, `options`?: `RootOptions`): `Promise<object | undefined>` | `boolean` | `undefined`
> Invoke command line argument parsing.
> 
>  The first argument is NOT a Runner, even though it has the signature
>  of one. This method is simply an entry point to start executing matchers/Runners.
> 
>  The return value from this method can either be a `Promise<object | undefined>` if
>  you are running asynchronous code, or a simple `object | undefined` if you have no
>  asynchronous code. An `undefined` return value means there was a failure in parsing.
>  At this point, you should show the help via a `showHelp(help)` call, and exit your
>  application.</object>
>
> **Interface**:
>  * ```typescript
>    export declare interface RootOptions {
>      // If `true`, then CMDed will fail if every argument is not consumed.
>      strict?: boolean;
> 
>      // Specify the input arguments, defaults to `process.argv.slice(2)`.
>      argv?: Array<string> | null;
> 
>      // Specify a custom parser for all argument parsing.
>      parser?: (context: RunnerContext, options?: object, index?: number) => object | undefined;
> 
>      // Specify a "user context" property name formatter.
>      formatter?: (name: string, context?: RunnerContext) => string;
> 
>      // Specify a custom "showHelp" method.
>      showHelp?: (subHelp: HelpInterface, help: HelpInterface, helpPath: string, context: RunnerContext) => void;
> 
>      // Specify the "help" object for your command.
>      help?: HelpInterface | null;
> 
>      // Specify the pattern of the argument that will trigger the help, default is `"--help"`.
>      helpArgPattern?: string | null;
>    }
>    ```
>
> **Arguments**:
>  * `entryMethod`: `((context: RunnerContext) => Promise<boolean>` | `boolean)`
>      > Specify entry point to start executing matchers and Runners.
>  * `options`?: `RootOptions`
>      > Specify `rootOptions` for parsing.
>
> **Return value**: `Promise<object | undefined>` | `boolean` | `undefined`


<br>



