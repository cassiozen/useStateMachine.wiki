Sending data together with events can be used to provide values that will then be used inside the effects or to update the context.

By default, all events are typed and you can send them by using the string notation (`send("UPDATE")`) or object notation (`send({ type: "UPDATE"})`). To augment an already typed event to include arbitrary data, you need to define it in the `schema`:

```typescript
const [machine, send] = useStateMachine({
  schema: {
    context: t<{ timeout?: number }>(),
    events: {
      PING: t<{ value: number }>()
    }
  },
  context: {timeout: undefined},
  initial: 'waiting',
  states: {
    waiting: {
      on: {
        PING: 'pinged'
      }
    },
    pinged: {
      effect({ setContext, event }) {
        setContext(c => ({ timeout: event?.value ?? 0 }));
      },
    }
  },
});

send({ type: 'PING', value: 150 })
```

**Note** that you don't need to declare all your events in the `schema`, only the ones you're adding arbitrary keys and values.



