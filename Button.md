Lets start with a review of the button code

I will provide you with the entire output of the code which is acquired here - src/components/Button/index.tsx

https://github.com/goobz22/goobs-repo/blob/production/src/components/Button/index.tsx

Lets keep it simple by looking at these components in context to the interface provided to them in buttons case that is
`
export interface CustomButtonProps
  extends Omit<ButtonProps, 'color' | 'variant'> {
  text?: string
  backgroundcolor?: string
  outlinecolor?: string
  fontcolor?: string
  fontlocation?: Alignment
  fontvariant?: keyof TypographyPropsVariantOverrides
  icon?: React.ReactNode | false
  iconcolor?: string
  iconsize?: string
  iconlocation?: 'left' | 'top' | 'right'
  variant?: 'text' | 'outlined' | 'contained'
  onClick?: () => void
  helperfooter?: HelperFooterMessage
  width?: string
  formname?: string
  name?: string
}
`

We use these props in the following manner