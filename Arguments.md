# class `Arguments`

Arguments interface class. This type
 wraps around an `Array<string>` and
 keeps track of which arguments have
 been "consumed" or not.</string>


#### <a name="property-args"></a>property `Arguments::args`: `Array<string>`
> Get a copy of the raw arguments as provided to [CMDed.CMDed](./CMDed#function-CMDed).


<br>

#### <a name="property-currentIndex"></a>property `Arguments::currentIndex`: `number`
> The current index into the arguments being parsed. This is updated
>      any time an argument is [consumed](./Arguments#method-consume)
>      or [unconsumed](./Arguments#method-unconsume). On an [unconsumed](./Arguments#method-unconsume)
>      call, this will be "rewound" if the `index` of the argument that
>      is "unconsumed" is less than the current value of `currentIndex`.


<br>

#### <a name="method-constructor"></a>method `Arguments::constructor`(`args`: `Array<string>`, `consumed`?: `Array<boolean>`): `Arguments`
> Construct a new instance of Arguments.
>
> **Arguments**:
>  * `args`: `Array<string>`
>      > An array of string arguments.
>  * `consumed`?: `Array<boolean>`
>      > The "consumed" status of each argument. If provided, this
>      >      must exactly match the length of the provided `args`.
>      >      Any `true` value in this array means the corresponding
>      >      argument has been consumed.
>
> **Return value**: `Arguments`


<br>

#### <a name="method-consume"></a>method `Arguments::consume`(`index`?: `number`): `string` | `undefined`
> Get an argument and also consume it.
> 
>  Call this and ignore the return value to mark any
>  argument as "consumed". This will return `undefined`
>  if the requested argument has already been "consumed".
>
> **Arguments**:
>  * `index`?: `number`
>      > The argument index to consume. If `null` or `undefined`, then
>      >      the `currentIndex` argument will be returned.
>
> **Return value**: `string` | `undefined`
>  > Return the argument requested, or `undefined` if the `index`
>  >    is out of bounds, or if the argument has already been "consumed".


<br>

#### <a name="method-get"></a>method `Arguments::get`(`index`?: `number`): `string` | `undefined`
> Get an argument without consuming it.
> 
>  This might be known as a "peek" in other similar systems.
>  It allows you to fetch any argument without consuming it,
>  and it will fetch the argument even if it is consumed.
>
> **Arguments**:
>  * `index`?: `number`
>      > The argument index to get. If `null` or `undefined`, then
>      >      the `currentIndex` argument will be returned.
>
> **Return value**: `string` | `undefined`
>  > Return the argument requested, or `undefined` if the `index`
>  >    is out of bounds.


<br>

#### <a name="method-getConsumed"></a>method `Arguments::getConsumed`(): `Array<string>`
> Return an array of arguments that have been consumed.
>  This array will be empty if no arguments have been consumed.
>
> **Return value**: `Array<string>`
>  > All consumed arguments.


<br>

#### <a name="method-getConsumedIndexes"></a>method `Arguments::getConsumedIndexes`(): `Array<number>`
> Return an array of indexes that have been consumed.
>  This array will be empty if no arguments have been consumed.
>
> **Return value**: `Array<number>`
>  > All consumed argument indexes.


<br>

#### <a name="method-getUnconsumed"></a>method `Arguments::getUnconsumed`(): `Array<string>`
> Return an array of arguments that have NOT been consumed.
>  This array will be empty if all arguments have been consumed.
>
> **Return value**: `Array<string>`
>  > All unconsumed arguments.


<br>

#### <a name="method-getUnconsumedIndexes"></a>method `Arguments::getUnconsumedIndexes`(): `Array<number>`
> Return an array of indexes that have NOT been consumed.
>  This array will be empty if all arguments have been consumed.
>
> **Return value**: `Array<number>`
>  > All unconsumed argument indexes.


<br>

#### <a name="method-iterate"></a>method `Arguments::iterate`(`callback`: `(context: ArgumentsIterateContext) => void`, `includeConsumed`?: `boolean` = `false`)
> Iterate all arguments.
> 
>  By default, this will skip consumed arguments,
>  unless you set the second argument to `true`.
>
> **Interface**:
>  * ```typescript
>    interface ArgumentsIterateContext {
>      value: string; // The argument.
>      index: number; // The index of this argument.
>      consumed: boolean; // `true` if the argument is consumed.
>      stop: () => void; // Call this to immediately stop iterating.
>    }
>    ```
>
> **Arguments**:
>  * `callback`: `(context: ArgumentsIterateContext) => void`
>      > Called for each argument iterated. If `stop` is called from the provided
>      >      context, then iteration will immediately halt.
>  * `includeConsumed`?: `boolean` *(Default: `false`)*
>      > If `true`, then also iterate consumed arguments.


<br>

#### <a name="method-reset"></a>method `Arguments::reset`()
> Reset everything.
> 
>  This will reset all arguments consumed status
>  so that no arguments are consumed, and will
>  also reset the `currentIndex` back to `0`.


<br>

#### <a name="method-resetConsumed"></a>method `Arguments::resetConsumed`(): `Arguments`
> Reset all consumed values.
> 
>  This resets the "consumed" status of all arguments,
>  marking all arguments as "unconsumed".
>
> **Return value**: `Arguments`


<br>

#### <a name="method-resetIndex"></a>method `Arguments::resetIndex`(): `Arguments`
> Reset the `currentIndex` back to zero.
>
> **Return value**: `Arguments`


<br>

#### <a name="method-slice"></a>method `Arguments::slice`(`args`: `Array<number>`): `Arguments`
> Create a copy of this Arguments instance.
> 
>  This works exactly like [Array.slice](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)
>  and will make a copy of this Arguments instance.
>  Simply provide a `start` and `end` arguments like you
>  would with [Array.slice](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice). Negative indexes are supported
>  just like with [Array.slice](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice).
>
> **Arguments**:
>  * `args`: `Array<number>`
>
> **Return value**: `Arguments`


<br>

#### <a name="method-unconsume"></a>method `Arguments::unconsume`(`index`: `number`): `string` | `undefined`
> Un-consume an argument and return its value.
> 
>  Call this to mark any argument as NOT "consumed" (unconsumed).
>
> **Arguments**:
>  * `index`: `number`
>      > The argument index to unconsume.
>
> **Return value**: `string` | `undefined`
>  > Return the argument requested, or `undefined` if the `index`
>  >    is out of bounds.


<br>



<br>



