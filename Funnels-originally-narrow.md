# Funnels originally narrow
Funnels originally narrow. However, most libraries that handle funnel states place them on the same level. I don’t like this. So, I created this library.

# Interface
I want users to be able to easily manage funnels using the following interface:
```tsx
<Funnel>
  <Funnel.Step screen={<UserNameStep />} >
    <Funnel.Step screen={<PasswordStep />} >
      <Funnel.Step screen={<PersonalInfoStep />} >
        <Funnel.Step screen={<CompletionStep />} />
      </Funnel.Step>
    </Funnel.Step>
  </Funnel.Step>
</Funnel>
```

Additionally, I want to use the same interface regardless of whether they are using `react-router-dom`, `@tanstack/router`, or `next/router` in both React and Next.js.